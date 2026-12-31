<script setup lang="ts">
import type { LocationQueryRaw } from 'vue-router';
import type { Facet } from '~/components/FilterPanel.vue';
import type { Hit, Row, Sort } from '~/utils/search';

const PAGE = 36;
const AUTO_MAX = 144;

const library = await useLibrary();
const route = useRoute();
const router = useRouter();
const { siteUrl, siteName, siteDescription } = useRuntimeConfig().public;

const fmt = (n: number) => n.toLocaleString('en-US');
const one = (v: unknown) => (typeof v === 'string' ? v : Array.isArray(v) && typeof v[0] === 'string' ? v[0] : '');

const rows = computed(() => library.value.index.map(toRow));
const total = computed(() => rows.value.length);
const cats = computed(() => library.value.categories.map((label) => ({ slug: slug(label), label })));
const eraList = computed(() => [...new Set(rows.value.map((r) => r.era))].sort((a, b) => eraRank(b) - eraRank(a)));
const tagTotals = computed(() => {
  const m = new Map<string, number>();
  for (const r of rows.value) for (const t of r.tags) m.set(t, (m.get(t) ?? 0) + 1);
  return m;
});
const popular = computed(() => [...tagTotals.value].sort((a, b) => b[1] - a[1]).slice(0, 18).map(([t]) => t));

const span = computed(() => {
  const ds = library.value.index.map((i) => decadeOf(i.era)).filter(Boolean);
  return ds.length ? `${Math.min(...ds)}s to ${Math.max(...ds)}s` : '';
});
const updated = computed(() => {
  const d = new Date(library.value.generatedAt);
  return Number.isNaN(d.getTime())
    ? ''
    : d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric', timeZone: 'UTC' });
});

const live = ref(false);
const query = computed(() => (live.value ? route.query : {}));
const cat = computed(() => {
  const v = one(query.value.cat);
  return cats.value.some((c) => c.slug === v) ? v : '';
});
const era = computed(() => {
  const v = one(query.value.era);
  return eraList.value.includes(v) ? v : '';
});
const tags = computed(() => [...new Set(one(query.value.tag).split(',').filter((t) => tagTotals.value.has(t)))]);
const text = ref('');
const ts = computed(() => tokens(text.value));
const sort = computed<Sort>(() => {
  const v = one(query.value.sort) as Sort;
  return v in sorters && (v !== 'match' || ts.value.length) ? v : ts.value.length ? 'match' : 'num';
});
const sortOptions = computed(() => SORTS.filter((o) => o.value !== 'match' || ts.value.length));

const density = ref<'comfortable' | 'compact'>('comfortable');
const setDensity = (mode: 'comfortable' | 'compact') => {
  density.value = mode;
  try {
    localStorage.setItem('pd-density', mode);
  } catch {}
};

const build = (patch: Record<string, string | undefined>): LocationQueryRaw => {
  const next: Record<string, string | undefined> = {
    q: text.value.trim() || undefined,
    cat: cat.value || undefined,
    era: era.value || undefined,
    tag: tags.value.join(',') || undefined,
    sort: one(query.value.sort) || undefined,
    ...patch,
  };
  return Object.fromEntries(Object.entries(next).filter(([, v]) => v));
};
const to = (patch: Record<string, string | undefined>) => ({ path: '/', query: build(patch) });
const go = (patch: Record<string, string | undefined>, replace = false) =>
  replace ? router.replace(to(patch)) : router.push(to(patch));

let qTimer: ReturnType<typeof setTimeout> | undefined;
watch(text, (v) => {
  if (!live.value) return;
  clearTimeout(qTimer);
  qTimer = setTimeout(() => {
    qTimer = undefined;
    const q = v.trim();
    if (q !== one(route.query.q)) go({ q: q || undefined }, true);
  }, 250);
});
watch(
  () => one(query.value.q),
  (v) => {
    if (!qTimer && v !== text.value.trim()) text.value = v;
  },
);

const setSort = (v: string) => go({ sort: v === (ts.value.length ? 'match' : 'num') ? undefined : v });

const scored = computed<Hit[]>(() => {
  const t = ts.value;
  if (!t.length) return rows.value.map((r) => ({ r, s: 0 }));
  const out: Hit[] = [];
  for (const r of rows.value) {
    const s = score(r, t);
    if (s) out.push({ r, s });
  }
  return out;
});
const keep = (h: Hit, skip?: 'cat' | 'era') =>
  (skip === 'cat' || !cat.value || h.r.cat === cat.value) &&
  (skip === 'era' || !era.value || h.r.era === era.value) &&
  tags.value.every((t) => h.r.tags.includes(t));
const results = computed(() => scored.value.filter((h) => keep(h)).sort(sorters[sort.value]));
const tally = (skip: 'cat' | 'era' | undefined, key: (r: Row) => string[]) => {
  const m = new Map<string, number>();
  for (const h of scored.value) if (keep(h, skip)) for (const k of key(h.r)) m.set(k, (m.get(k) ?? 0) + 1);
  return m;
};
const catCount = computed(() => tally('cat', (r) => [r.cat]));
const eraCount = computed(() => tally('era', (r) => [r.era]));
const tagCount = computed(() => tally(undefined, (r) => r.tags));

const facets = computed(() => {
  const all: Facet = {
    slug: 'all',
    label: 'All styles',
    count: [...catCount.value.values()].reduce((a, b) => a + b, 0),
    on: !cat.value,
    to: to({ cat: undefined }),
  };
  const catF: Facet[] = cats.value.map((c) => ({
    ...c,
    count: catCount.value.get(c.slug) ?? 0,
    on: cat.value === c.slug,
    to: to({ cat: cat.value === c.slug ? undefined : c.slug }),
  }));
  const eraF: Facet[] = eraList.value.map((e) => ({
    slug: e,
    label: eraLabel(e),
    count: eraCount.value.get(e) ?? 0,
    on: era.value === e,
    to: to({ era: era.value === e ? undefined : e }),
  }));
  const tagF: Facet[] = [...new Set([...tags.value, ...popular.value])].map((t) => {
    const on = tags.value.includes(t);
    const next = on ? tags.value.filter((x) => x !== t) : [...tags.value, t];
    return { slug: t, label: tagLabel(t), count: tagCount.value.get(t) ?? 0, on, to: to({ tag: next.join(',') || undefined }) };
  });
  return { all, cats: catF, eras: eraF, tags: tagF };
});

const active = computed(() => [
  ...(text.value.trim() ? [{ key: 'q', label: `"${text.value.trim()}"`, to: to({ q: undefined }) }] : []),
  ...(cat.value ? [{ key: 'cat', label: cats.value.find((c) => c.slug === cat.value)?.label ?? cat.value, to: to({ cat: undefined }) }] : []),
  ...(era.value ? [{ key: 'era', label: eraLabel(era.value), to: to({ era: undefined }) }] : []),
  ...tags.value.map((t) => ({ key: `tag-${t}`, label: tagLabel(t), to: to({ tag: tags.value.filter((x) => x !== t).join(',') || undefined }) })),
]);
const filterCount = computed(() => (cat.value ? 1 : 0) + (era.value ? 1 : 0) + tags.value.length);

const surpriseMe = () => {
  const pool = results.value.length ? results.value.map((h) => h.r.item) : library.value.index;
  if (!pool.length) return;
  const pick = pool[Math.floor(Math.random() * pool.length)];
  if (pick) navigateTo(`/design/${pick.id}/`);
};

const limit = ref(PAGE);
const shown = computed(() => results.value.slice(0, limit.value));
const rest = computed(() => results.value.length - shown.value.length);
const sentinel = useTemplateRef<HTMLElement>('sentinel');
let io: IntersectionObserver | undefined;

const recheck = () =>
  nextTick(() => {
    if (io && sentinel.value) {
      io.unobserve(sentinel.value);
      io.observe(sentinel.value);
    }
  });
const more = () => {
  if (limit.value >= Math.min(AUTO_MAX, results.value.length)) return;
  limit.value += PAGE;
  recheck();
};
const showMore = () => (limit.value += PAGE);

watch([text, cat, era, () => tags.value.join(), sort], () => {
  limit.value = PAGE;
  recheck();
});

const announce = ref('');
let aTimer: ReturnType<typeof setTimeout> | undefined;
watch(
  () => results.value.length,
  (n) => {
    clearTimeout(aTimer);
    aTimer = setTimeout(() => (announce.value = `${fmt(n)} ${n === 1 ? 'style' : 'styles'} found`), 600);
  },
);

const field = useTemplateRef<HTMLInputElement>('field');
const typing = (t: EventTarget | null) =>
  t instanceof HTMLElement && (t.isContentEditable || /^(INPUT|TEXTAREA|SELECT)$/.test(t.tagName));
const onKey = (e: KeyboardEvent) => {
  if ((e.key === '/' && !typing(e.target)) || (e.key.toLowerCase() === 'k' && (e.metaKey || e.ctrlKey))) {
    e.preventDefault();
    field.value?.focus();
    field.value?.select();
  }
};
const onEsc = () => {
  if (text.value) text.value = '';
  else field.value?.blur();
};
const clear = () => {
  text.value = '';
  field.value?.focus();
};

const sheet = useTemplateRef<HTMLDialogElement>('sheet');
const sheetOpen = ref(false);
const openSheet = () => {
  sheetOpen.value = true;
  sheet.value?.showModal();
};
const closeSheet = () => sheet.value?.close();
const onSheetClick = (e: MouseEvent) => {
  if (e.target === sheet.value) closeSheet();
};

const toast = ref('');
let tTimer: ReturnType<typeof setTimeout> | undefined;
const onCopied = (name: string, ok: boolean) => {
  toast.value = ok ? `Full prompt copied: ${name}` : `Could not copy. Open ${name} to copy the prompt.`;
  clearTimeout(tTimer);
  tTimer = setTimeout(() => (toast.value = ''), 2600);
};

const directory = computed(() =>
  cats.value.map((c) => ({
    label: c.label,
    items: rows.value
      .filter((r) => r.cat === c.slug)
      .map((r) => ({ id: r.item.id, name: r.item.name, num: r.item.id.split('-')[0] ?? '' })),
  })),
);

onMounted(() => {
  try {
    const saved = localStorage.getItem('pd-density');
    if (saved === 'compact' || saved === 'comfortable') density.value = saved;
  } catch {}
  io = new IntersectionObserver(([e]) => e?.isIntersecting && more(), { rootMargin: '800px 0px' });
  if (sentinel.value) io.observe(sentinel.value);
  window.addEventListener('keydown', onKey);
  live.value = true;
});

onBeforeUnmount(() => {
  io?.disconnect();
  window.removeEventListener('keydown', onKey);
  [qTimer, aTimer, tTimer].forEach(clearTimeout);
});

const pageTitle = `${siteName} - ${fmt(total.value)} UI Theme Prompts with Live Demos`;

useSeoMeta({
  title: pageTitle,
  description: siteDescription,
  ogTitle: pageTitle,
  ogDescription: siteDescription,
  ogType: 'website',
  ogUrl: `${siteUrl}/`,
  ogImage: `${siteUrl}/og.png`,
  ogImageWidth: 1200,
  ogImageHeight: 630,
  ogImageAlt: `${siteName} library of UI theme previews`,
  twitterTitle: pageTitle,
  twitterDescription: siteDescription,
  twitterImage: `${siteUrl}/og.png`,
});

useHead({
  link: [{ rel: 'canonical', href: `${siteUrl}/` }],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@graph': [
          { '@type': 'WebSite', '@id': `${siteUrl}/#website`, url: `${siteUrl}/`, name: siteName, description: siteDescription, inLanguage: 'en' },
          {
            '@type': 'CollectionPage',
            '@id': `${siteUrl}/#collection`,
            url: `${siteUrl}/`,
            name: pageTitle,
            description: siteDescription,
            isPartOf: { '@id': `${siteUrl}/#website` },
            about: cats.value.map((c) => ({ '@type': 'Thing', name: c.label })),
            mainEntity: { '@type': 'ItemList', numberOfItems: total.value },
          },
        ],
      }),
    },
  ],
});
</script>

<template>
  <div class="pg">
    <SiteHeader :search="false" :count="fmt(total)" />

    <main class="pg__main">
      <section class="hero" aria-labelledby="hero-title">
        <div class="hero__copy">
          <h1 id="hero-title" class="hero__title">UI theme prompts with live demos</h1>
          <p class="hero__sub">
            Browse {{ fmt(total) }} interface styles, inspect the live page, and copy the complete build prompt into your AI coding agent.
          </p>
        </div>

        <dl class="hero__stats mono">
          <div class="hero__stat">
            <dt>Styles</dt>
            <dd>{{ fmt(total) }}</dd>
          </div>
          <div class="hero__stat">
            <dt>Categories</dt>
            <dd>{{ cats.length }}</dd>
          </div>
          <div v-if="span" class="hero__stat">
            <dt>Span</dt>
            <dd>{{ span }}</dd>
          </div>
          <div v-if="updated" class="hero__stat">
            <dt>Updated</dt>
            <dd><time :datetime="library.generatedAt">{{ updated }}</time></dd>
          </div>
        </dl>
      </section>

      <div class="tb">
        <div class="tb__inner">
          <div class="tb__row">
            <form class="tb__search" role="search" @submit.prevent="field?.blur()">
              <label for="q" class="sr-only">Search styles</label>
              <span class="material-symbols-rounded tb__icon" aria-hidden="true">search</span>
              <input
                id="q"
                ref="field"
                v-model="text"
                class="tb__input"
                type="search"
                placeholder="Search by name, mood, era, or keyword"
                autocomplete="off"
                spellcheck="false"
                maxlength="80"
                enterkeyhint="search"
                aria-describedby="q-hint"
                @keydown.esc.prevent="onEsc"
              />
              <span id="q-hint" class="sr-only">Press slash or Command K to jump to search.</span>
              <button v-if="text" type="button" class="tb__clear" aria-label="Clear search" @click="clear">
                <span class="material-symbols-rounded" aria-hidden="true">close</span>
              </button>
              <span v-else class="tb__kbds" aria-hidden="true">
                <kbd class="tb__kbd mono">/</kbd>
                <kbd class="tb__kbd mono">⌘K</kbd>
              </span>
            </form>

            <p class="tb__count mono">
              <strong>{{ fmt(results.length) }}</strong>
              <span class="tb__of"> / {{ fmt(total) }}</span>
            </p>

            <div class="tb__controls">
              <button
                type="button"
                class="tb__random"
                aria-label="Open a random style"
                title="Surprise me"
                @click="surpriseMe"
              >
                <span class="material-symbols-rounded" aria-hidden="true">shuffle</span>
                <span class="tb__randomtxt">Surprise me</span>
              </button>

              <div class="tb__seg" role="group" aria-label="Grid density">
                <button
                  type="button"
                  class="tb__segbtn"
                  :class="{ 'tb__segbtn--on': density === 'comfortable' }"
                  :aria-pressed="density === 'comfortable'"
                  aria-label="Comfortable 3 column grid"
                  title="Comfortable view"
                  @click="setDensity('comfortable')"
                >
                  <span class="material-symbols-rounded" aria-hidden="true">grid_view</span>
                </button>
                <button
                  type="button"
                  class="tb__segbtn"
                  :class="{ 'tb__segbtn--on': density === 'compact' }"
                  :aria-pressed="density === 'compact'"
                  aria-label="Compact 4 column grid"
                  title="Compact view"
                  @click="setDensity('compact')"
                >
                  <span class="material-symbols-rounded" aria-hidden="true">view_comfy_alt</span>
                </button>
              </div>

              <label class="tb__sort">
                <span class="sr-only">Sort styles</span>
                <select class="tb__select" :value="sort" @change="setSort(($event.target as HTMLSelectElement).value)">
                  <option v-for="o in sortOptions" :key="o.value" :value="o.value">{{ o.label }}</option>
                </select>
                <span class="material-symbols-rounded tb__caret" aria-hidden="true">expand_more</span>
              </label>

              <button type="button" class="tb__filters" aria-haspopup="dialog" @click="openSheet">
                <span class="material-symbols-rounded" aria-hidden="true">tune</span>
                <span>Filters</span>
                <span v-if="filterCount" class="tb__badge mono">{{ filterCount }}</span>
              </button>
            </div>
          </div>

          <nav class="tb__cats" aria-label="Categories">
            <NuxtLink
              v-for="c in [facets.all, ...facets.cats]"
              :key="c.slug"
              :to="c.to"
              class="tb__cat"
              :class="{ 'tb__cat--on': c.on }"
              :aria-current="c.on ? 'true' : undefined"
              :prefetch="false"
            >
              <span>{{ c.label }}</span>
              <span class="mono">{{ c.count }}</span>
            </NuxtLink>
          </nav>
        </div>
      </div>

      <div class="lib">
        <aside class="lib__side" aria-label="Filters">
          <FilterPanel idp="side" v-bind="facets" />
        </aside>

        <section class="lib__main" aria-labelledby="res-h">
          <h2 id="res-h" class="lib__h mono">
            <strong>{{ fmt(results.length) }}</strong> {{ results.length === 1 ? 'style' : 'styles' }}
          </h2>

          <ul v-if="active.length" class="lib__active" aria-label="Active filters">
            <li v-for="a in active" :key="a.key">
              <NuxtLink :to="a.to" class="lib__pill" :aria-label="`Remove filter ${a.label}`" :prefetch="false">
                <span>{{ a.label }}</span>
                <span class="material-symbols-rounded" aria-hidden="true">close</span>
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/" class="lib__reset" :prefetch="false">Clear all</NuxtLink>
            </li>
          </ul>

          <ul v-if="shown.length" class="grid" :class="`grid--${density}`">
            <li v-for="(h, i) in shown" :key="h.r.item.id" class="grid__cell">
              <DesignCard :item="h.r.item" :eager="i < 4" @copied="onCopied" />
            </li>
          </ul>

          <div v-else class="empty">
            <span class="material-symbols-rounded empty__icon" aria-hidden="true">search_off</span>
            <h3 class="empty__title">No styles match that query</h3>
            <p class="empty__text">
              Try a broader term, check spelling, or clear a filter. Search covers titles, moods, eras, and descriptions.
            </p>
            <div class="empty__acts">
              <NuxtLink to="/" class="btn btn--primary" :prefetch="false">Clear search and filters</NuxtLink>
              <NuxtLink
                v-for="s in ['brutalist', 'glass', 'editorial', 'retro']"
                :key="s"
                :to="{ path: '/', query: { q: s } }"
                class="btn"
                :prefetch="false"
              >
                {{ s }}
              </NuxtLink>
            </div>
          </div>

          <div ref="sentinel" class="lib__sentinel" aria-hidden="true"></div>

          <div v-if="rest > 0" class="lib__more">
            <button type="button" class="btn btn--primary" @click="showMore">
              Load {{ Math.min(PAGE, rest) }} more
            </button>
            <span class="lib__progress mono">{{ fmt(shown.length) }} of {{ fmt(results.length) }} shown</span>
          </div>
        </section>
      </div>

      <LazyThemeDirectory hydrate-never :total="fmt(total)" :groups="directory" />
    </main>

    <footer class="ft">
      <div class="ft__inner">
        <p class="ft__brand">design-x</p>
        <p class="ft__note">Demos are generated from each prompt. Review the output before shipping to production.</p>
        <a href="#hero-title" class="ft__top">Back to top</a>
      </div>
    </footer>

    <p class="sr-only" role="status">{{ announce }}</p>
    <div class="toast" role="status" aria-live="polite">
      <p v-if="toast" class="toast__msg">
        <span class="material-symbols-rounded" aria-hidden="true">check_circle</span>
        <span>{{ toast }}</span>
      </p>
    </div>

    <dialog ref="sheet" class="sheet" aria-labelledby="sheet-h" @close="sheetOpen = false" @click="onSheetClick">
      <div class="sheet__in">
        <div class="sheet__head">
          <h2 id="sheet-h" class="sheet__title">Filters</h2>
          <button type="button" class="sheet__x" aria-label="Close filters" @click="closeSheet">
            <span class="material-symbols-rounded" aria-hidden="true">close</span>
          </button>
        </div>
        <div class="sheet__body">
          <label class="sheet__sort">
            <span class="sheet__sortlbl">Sort by</span>
            <span class="sheet__selwrap">
              <select class="tb__select" :value="sort" @change="setSort(($event.target as HTMLSelectElement).value)">
                <option v-for="o in sortOptions" :key="o.value" :value="o.value">{{ o.label }}</option>
              </select>
              <span class="material-symbols-rounded tb__caret" aria-hidden="true">expand_more</span>
            </span>
          </label>
          <FilterPanel v-if="sheetOpen" idp="sheet" v-bind="facets" />
        </div>
        <div class="sheet__foot">
          <NuxtLink v-if="filterCount" :to="to({ cat: undefined, era: undefined, tag: undefined })" class="btn" :prefetch="false">
            Reset
          </NuxtLink>
          <button type="button" class="btn btn--primary sheet__done" @click="closeSheet">
            Show {{ fmt(results.length) }} {{ results.length === 1 ? 'style' : 'styles' }}
          </button>
        </div>
      </div>
    </dialog>
  </div>
</template>

<style scoped>
.pg {
  --pad: clamp(1rem, 3vw, 2rem);
  --tb-h: 64px;
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}

.pg__main {
  flex: 1;
  width: 100%;
  max-width: 1680px;
  margin: 0 auto;
  padding: 0 var(--pad) 2rem;
}

/* Compact hero */

.hero {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1.5rem 0 1.25rem;
}

.hero__copy {
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
  min-width: 0;
}

.hero__title {
  font-family: var(--font-display);
  font-size: clamp(1.5rem, 2.6vw, 2.125rem);
  font-weight: 700;
  line-height: 1.12;
  letter-spacing: -0.03em;
  text-wrap: balance;
  color: var(--text);
}

.hero__sub {
  max-width: 62ch;
  font-size: 0.9375rem;
  line-height: 1.5;
  color: var(--text-dim);
}

.hero__stats {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.25rem;
}

.hero__stat {
  display: flex;
  align-items: baseline;
  gap: 0.375rem;
}

.hero__stat dt {
  font-size: 0.75rem;
  color: var(--text-faint);
}

.hero__stat dd {
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--text);
}

/* Sticky command toolbar */

.tb {
  position: sticky;
  top: 0;
  z-index: 20;
  margin: 0 calc(var(--pad) * -1);
  padding: 0.625rem var(--pad);
  border-block: 1px solid var(--border);
  background: color-mix(in oklch, var(--bg) 88%, transparent);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

@media (prefers-reduced-transparency: reduce) {
  .tb {
    background: var(--bg);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}

.tb__inner {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.tb__row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  grid-template-areas: 'search controls';
  align-items: center;
  gap: 0.5rem 0.75rem;
}

.tb__search {
  grid-area: search;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  height: 44px;
  padding: 0 0.5rem 0 0.75rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  transition:
    border-color var(--transition-fast),
    box-shadow var(--transition-fast);
}

.tb__search:focus-within {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

.tb__icon {
  font-size: 20px;
  color: var(--text-faint);
}

.tb__input {
  flex: 1;
  min-width: 0;
  height: 100%;
  border: 0;
  background: none;
  font-size: 1rem;
}

.tb__input:focus {
  outline: none;
}

.tb__input::placeholder {
  color: var(--text-faint);
}

.tb__input::-webkit-search-cancel-button {
  appearance: none;
}

.tb__kbds {
  display: none;
  align-items: center;
  gap: 0.25rem;
  flex-shrink: 0;
}

.tb__kbd {
  display: grid;
  place-items: center;
  min-width: 1.5rem;
  height: 1.5rem;
  padding: 0 0.3125rem;
  border: 1px solid var(--border);
  border-radius: var(--radius-xs);
  background: var(--bg-muted);
  font-size: 0.75rem;
  color: var(--text-faint);
}

.tb__clear {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: var(--radius-sm);
  color: var(--text-dim);
}

.tb__clear .material-symbols-rounded {
  font-size: 18px;
}

.tb__count {
  display: none;
  font-size: 0.8125rem;
  color: var(--text-faint);
  white-space: nowrap;
}

.tb__count strong {
  font-weight: 600;
  color: var(--text);
}

.tb__controls {
  grid-area: controls;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.tb__random {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.375rem;
  min-width: 44px;
  height: 44px;
  padding: 0 0.625rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--text);
  white-space: nowrap;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    transform var(--transition-fast);
}

.tb__random .material-symbols-rounded {
  font-size: 18px;
  color: var(--accent);
}

.tb__randomtxt {
  display: none;
}

.tb__random:active {
  transform: scale(0.97);
}

/* Filled segmented control with concentric radii (outer 10px, pad 3px, inner 7px -> using 12px/4px/8px) */
.tb__seg {
  display: none;
  align-items: center;
  gap: 2px;
  padding: 4px;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  background: var(--bg-muted);
}

.tb__segbtn {
  display: grid;
  place-items: center;
  width: 32px;
  height: 30px;
  border-radius: var(--radius-md);
  color: var(--text-faint);
  transition:
    background-color var(--transition-fast),
    color var(--transition-fast),
    box-shadow var(--transition-fast);
}

.tb__segbtn .material-symbols-rounded {
  font-size: 18px;
}

.tb__segbtn--on {
  background: var(--bg-raised);
  color: var(--text);
  box-shadow: 0 1px 2px var(--shadow-card);
}

.tb__sort {
  position: relative;
  display: none;
  align-items: center;
}

.tb__select {
  appearance: none;
  height: 40px;
  padding: 0 2rem 0 0.75rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--text);
  cursor: pointer;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast);
}

.tb__caret {
  position: absolute;
  right: 0.5rem;
  font-size: 18px;
  color: var(--text-faint);
  pointer-events: none;
}

.tb__filters {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  height: 44px;
  padding: 0 0.75rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--text);
}

.tb__filters .material-symbols-rounded {
  font-size: 18px;
}

.tb__badge {
  display: grid;
  place-items: center;
  min-width: 1.25rem;
  height: 1.25rem;
  padding: 0 0.25rem;
  border-radius: var(--radius-pill);
  background: var(--accent);
  color: var(--accent-ink);
  font-size: 0.75rem;
}

/* Mobile/tablet category strip */
.tb__cats {
  display: flex;
  gap: 0.375rem;
  margin: 0 calc(var(--pad) * -1);
  padding: 0 var(--pad);
  overflow-x: auto;
  scrollbar-width: none;
  scroll-padding-inline: var(--pad);
  mask-image: linear-gradient(90deg, black 88%, transparent);
}

.tb__cats::-webkit-scrollbar {
  display: none;
}

.tb__cat {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  min-height: 36px;
  padding: 0 0.75rem;
  border: 1px solid var(--border);
  border-radius: var(--radius-pill);
  background: var(--bg-raised);
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--text-dim);
  white-space: nowrap;
  text-decoration: none;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    color var(--transition-fast);
}

.tb__cat .mono {
  font-size: 0.75rem;
  color: var(--text-faint);
}

.tb__cat--on {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-ink);
  font-weight: 600;
}

.tb__cat--on .mono {
  color: inherit;
  opacity: 0.85;
}

/* Library layout */

.lib {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1.5rem;
  padding-top: 1.25rem;
}

.lib__side {
  display: none;
}

.lib__main {
  min-width: 0;
}

.lib__h {
  margin-bottom: 0.75rem;
  font-size: 0.8125rem;
  font-weight: 400;
  color: var(--text-faint);
}

.lib__h strong {
  font-weight: 600;
  color: var(--text);
}

.lib__active {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.375rem;
  margin-bottom: 1rem;
}

.lib__pill {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  min-height: 32px;
  max-width: 100%;
  padding: 0 0.5rem 0 0.75rem;
  border: 1px solid var(--accent-border);
  border-radius: var(--radius-pill);
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 0.8125rem;
  font-weight: 600;
  text-decoration: none;
  overflow-wrap: anywhere;
}

.lib__pill .material-symbols-rounded {
  font-size: 16px;
}

.lib__reset {
  display: inline-flex;
  align-items: center;
  min-height: 32px;
  padding: 0 0.5rem;
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--text-dim);
  text-underline-offset: 3px;
}

/* Grid */

.grid {
  list-style: none;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1rem;
}

.grid__cell {
  min-width: 0;
}

.lib__sentinel {
  height: 1px;
}

.lib__more {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.75rem 1.25rem;
  padding: 2rem 0 0.5rem;
}

.lib__progress {
  font-size: 0.8125rem;
  color: var(--text-faint);
}

/* Buttons */

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  min-height: 44px;
  padding: 0 1.125rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  color: var(--text);
  font-size: 0.875rem;
  font-weight: 600;
  text-decoration: none;
  white-space: nowrap;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    color var(--transition-fast),
    transform var(--transition-fast);
}

.btn--primary {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-ink);
}

.btn:active {
  transform: scale(0.98);
}

@media (hover: hover) and (pointer: fine) {
  .tb__clear:hover {
    background: var(--bg-hover);
    color: var(--text);
  }

  .tb__random:hover,
  .tb__filters:hover,
  .tb__select:hover,
  .btn:hover {
    background: var(--bg-hover);
    border-color: var(--border-ui);
  }

  .btn--primary:hover {
    background: var(--accent-hover);
    border-color: var(--accent-hover);
    color: var(--accent-ink);
  }

  .tb__segbtn:not(.tb__segbtn--on):hover {
    color: var(--text);
  }

  .tb__cat:not(.tb__cat--on):hover {
    background: var(--bg-hover);
    border-color: var(--border-strong);
    color: var(--text);
  }

  .lib__reset:hover {
    color: var(--text);
  }
}

/* Empty state */

.empty {
  display: grid;
  justify-items: start;
  gap: 0.625rem;
  max-width: 38rem;
  padding: 2.5rem 0;
}

.empty__icon {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  background: var(--bg-raised);
  font-size: 22px;
  color: var(--text-faint);
}

.empty__title {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
}

.empty__text {
  font-size: 0.9375rem;
  color: var(--text-dim);
}

.empty__acts {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

/* Footer */

.ft {
  border-top: 1px solid var(--border);
  background: var(--bg-raised);
}

.ft__inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem 1.5rem;
  max-width: 1680px;
  margin: 0 auto;
  padding: 1.25rem var(--pad) 2rem;
  font-size: 0.875rem;
  color: var(--text-dim);
}

.ft__brand {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--text);
}

.ft__note {
  flex: 1 1 18rem;
}

.ft__top {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  font-weight: 500;
  color: var(--text);
  text-decoration: none;
}

@media (hover: hover) and (pointer: fine) {
  .ft__top:hover {
    color: var(--accent);
  }
}

/* Toast */

.toast {
  position: fixed;
  left: 50%;
  bottom: max(1rem, env(safe-area-inset-bottom));
  z-index: 50;
  translate: -50% 0;
  width: max-content;
  max-width: calc(100vw - 2rem);
  pointer-events: none;
}

.toast__msg {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.625rem 1rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--ink);
  color: var(--ink-on);
  font-size: 0.875rem;
  font-weight: 500;
  box-shadow: 0 14px 32px -12px var(--shadow);
  transition:
    opacity 180ms var(--ease-out),
    translate 180ms var(--ease-out);
}

.toast__msg .material-symbols-rounded {
  font-size: 18px;
}

@starting-style {
  .toast__msg {
    opacity: 0;
    translate: 0 8px;
  }
}

/* Mobile filter dialog */

.sheet {
  width: 100%;
  max-width: 100%;
  max-height: min(88dvh, 44rem);
  margin: auto 0 0;
  padding: 0;
  border: 0;
  border-top: 1px solid var(--border);
  border-radius: 16px 16px 0 0;
  background: var(--bg);
  color: var(--text);
  transition:
    translate 260ms var(--ease-drawer),
    overlay 260ms allow-discrete,
    display 260ms allow-discrete;
  translate: 0 100%;
}

.sheet[open] {
  translate: 0 0;
}

@starting-style {
  .sheet[open] {
    translate: 0 100%;
  }
}

.sheet::backdrop {
  background: oklch(0.1 0.01 255 / 0.52);
  opacity: 0;
  transition:
    opacity 240ms var(--ease-out),
    overlay 240ms allow-discrete,
    display 240ms allow-discrete;
}

.sheet[open]::backdrop {
  opacity: 1;
}

@starting-style {
  .sheet[open]::backdrop {
    opacity: 0;
  }
}

.sheet__in {
  display: flex;
  flex-direction: column;
  max-height: inherit;
}

.sheet__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 0.75rem 0.75rem 1.25rem;
  border-bottom: 1px solid var(--border);
}

.sheet__title {
  font-family: var(--font-display);
  font-size: 1.125rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.sheet__x {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: var(--radius-md);
}

.sheet__body {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  overscroll-behavior: contain;
  padding: 1.25rem;
}

.sheet__foot {
  display: flex;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem max(0.75rem, env(safe-area-inset-bottom));
  border-top: 1px solid var(--border);
  background: var(--bg-raised);
}

.sheet__done {
  flex: 1;
}

.sheet__sort {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.sheet__sortlbl {
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--text-dim);
}

.sheet__selwrap {
  position: relative;
  display: flex;
  align-items: center;
}

@media (pointer: coarse) {
  .tb__cat,
  .lib__pill,
  .lib__reset {
    min-height: 44px;
  }

  .tb__select {
    height: 44px;
  }
}

@media (min-width: 600px) {
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .tb__row {
    grid-template-columns: minmax(0, 1fr) auto auto;
    grid-template-areas: 'search count controls';
  }

  .tb__count {
    display: block;
    grid-area: count;
  }

  .tb__kbds {
    display: flex;
  }

  .tb__sort {
    display: flex;
  }

  .tb__search {
    height: 40px;
  }

  .tb__input {
    font-size: 0.875rem;
  }

  .tb__random,
  .tb__filters {
    height: 40px;
    min-width: 40px;
  }

  .lib__h {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }

  .sheet__sort {
    display: none;
  }
}

@media (min-width: 1024px) {
  .hero {
    flex-direction: row;
    align-items: flex-end;
    justify-content: space-between;
    gap: 2rem;
    padding: 1.5rem 0 1.25rem;
  }

  .hero__stats {
    flex-shrink: 0;
    gap: 1.5rem;
    padding-bottom: 0.125rem;
  }

  .hero__stat {
    flex-direction: column;
    gap: 0.125rem;
  }

  .tb__row {
    grid-template-columns: minmax(0, 34rem) 1fr auto;
    grid-template-areas: 'search count controls';
  }

  .tb__count {
    justify-self: start;
  }

  .tb__randomtxt {
    display: inline;
  }

  .tb__random {
    padding: 0 0.75rem;
  }

  .tb__seg {
    display: inline-flex;
  }

  .tb__filters,
  .tb__cats {
    display: none;
  }

  .lib {
    grid-template-columns: 15.5rem minmax(0, 1fr);
    gap: 2rem;
    padding-top: 1.25rem;
  }

  .lib__side {
    display: block;
    position: sticky;
    top: calc(var(--tb-h) + 1rem);
    align-self: start;
    max-height: calc(100dvh - var(--tb-h) - 2rem);
    overflow-y: auto;
    overscroll-behavior: contain;
    padding-right: 0.25rem;
    scrollbar-width: thin;
  }

  .grid--comfortable {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
  }

  .grid--compact {
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 0.875rem;
  }
}

@media (min-width: 1520px) {
  .grid--comfortable {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  .grid--compact {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }
}

@media (prefers-reduced-motion: reduce) {
  .sheet,
  .sheet[open],
  .toast__msg {
    translate: none;
  }

  .sheet {
    transition:
      opacity 200ms ease-out,
      overlay 200ms allow-discrete,
      display 200ms allow-discrete;
    opacity: 0;
  }

  .sheet[open] {
    opacity: 1;
  }

  @starting-style {
    .sheet[open] {
      translate: none;
      opacity: 0;
    }

    .toast__msg {
      translate: none;
    }
  }

  .btn:active,
  .tb__random:active {
    transform: none;
  }
}
</style>
