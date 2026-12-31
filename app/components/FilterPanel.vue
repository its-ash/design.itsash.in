<script setup lang="ts">
import type { RouteLocationRaw } from 'vue-router';

export interface Facet {
  slug: string;
  label: string;
  count: number;
  on: boolean;
  to: RouteLocationRaw;
}

defineProps<{ all: Facet; cats: Facet[]; eras: Facet[]; tags: Facet[]; idp: string }>();
</script>

<template>
  <div class="fp">
    <details class="fp__grp" open>
      <summary :id="`${idp}-cat`" class="fp__sum">
        <span class="fp__h">Category</span>
        <span class="material-symbols-rounded fp__chev" aria-hidden="true">expand_more</span>
      </summary>
      <ul class="fp__list" :aria-labelledby="`${idp}-cat`">
        <li v-for="c in [all, ...cats]" :key="c.slug">
          <NuxtLink
            :to="c.to"
            class="fp__row"
            :class="{ 'fp__row--on': c.on, 'fp__row--zero': !c.count && !c.on }"
            :aria-current="c.on ? 'true' : undefined"
            :prefetch="false"
          >
            <span class="fp__label">{{ c.label }}</span>
            <span class="fp__n mono">{{ c.count }}</span>
          </NuxtLink>
        </li>
      </ul>
    </details>

    <details class="fp__grp" open>
      <summary :id="`${idp}-era`" class="fp__sum">
        <span class="fp__h">Era</span>
        <span class="material-symbols-rounded fp__chev" aria-hidden="true">expand_more</span>
      </summary>
      <ul class="fp__chips" :aria-labelledby="`${idp}-era`">
        <li v-for="e in eras" :key="e.slug">
          <NuxtLink
            :to="e.to"
            class="fp__chip"
            :class="{ 'fp__chip--on': e.on, 'fp__row--zero': !e.count && !e.on }"
            :aria-current="e.on ? 'true' : undefined"
            :prefetch="false"
          >
            <span>{{ e.label }}</span>
            <span class="fp__n mono">{{ e.count }}</span>
          </NuxtLink>
        </li>
      </ul>
    </details>

    <details class="fp__grp" open>
      <summary :id="`${idp}-tag`" class="fp__sum">
        <span class="fp__h">Mood and material</span>
        <span class="material-symbols-rounded fp__chev" aria-hidden="true">expand_more</span>
      </summary>
      <ul class="fp__chips" :aria-labelledby="`${idp}-tag`">
        <li v-for="t in tags" :key="t.slug">
          <NuxtLink
            :to="t.to"
            class="fp__chip"
            :class="{ 'fp__chip--on': t.on, 'fp__row--zero': !t.count && !t.on }"
            :aria-current="t.on ? 'true' : undefined"
            :prefetch="false"
          >
            <span v-if="t.on" class="material-symbols-rounded fp__x" aria-hidden="true">check</span>
            <span>{{ t.label }}</span>
            <span class="fp__n mono">{{ t.count }}</span>
          </NuxtLink>
        </li>
      </ul>
    </details>
  </div>
</template>

<style scoped>
.fp {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.fp__grp {
  display: flex;
  flex-direction: column;
}

.fp__sum {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  min-height: 32px;
  margin-bottom: 0.5rem;
  cursor: pointer;
  list-style: none;
  border-radius: var(--radius-sm);
  color: var(--text-dim);
}

.fp__sum::-webkit-details-marker {
  display: none;
}

.fp__h {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  color: var(--text-dim);
}

.fp__chev {
  font-size: 18px;
  color: var(--text-faint);
  transition: transform var(--transition-fast);
}

.fp__grp:not([open]) > .fp__sum .fp__chev {
  transform: rotate(-90deg);
}

.fp__list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.fp__row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  min-height: 36px;
  padding: 0 0.625rem;
  border: 1px solid transparent;
  border-radius: var(--radius-md);
  font-size: 0.875rem;
  color: var(--text-dim);
  text-decoration: none;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    color var(--transition-fast);
}

.fp__label {
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.fp__n {
  font-size: 0.75rem;
  color: var(--text-faint);
}

.fp__row--on {
  background: var(--accent-soft);
  border-color: var(--accent-border);
  color: var(--accent);
  font-weight: 600;
}

.fp__row--on .fp__n {
  color: var(--accent);
}

.fp__row--zero {
  color: var(--text-faint);
  opacity: 0.7;
}

.fp__chips {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  gap: 0.375rem;
}

.fp__chip {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  min-height: 32px;
  padding: 0 0.625rem;
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  background: var(--bg-raised);
  font-size: 0.8125rem;
  color: var(--text-dim);
  text-decoration: none;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    color var(--transition-fast);
}

.fp__chip--on {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-ink);
  font-weight: 600;
}

.fp__chip--on .fp__n {
  color: inherit;
  opacity: 0.85;
}

.fp__x {
  font-size: 15px;
  margin-left: -0.125rem;
}

@media (hover: hover) and (pointer: fine) {
  .fp__sum:hover .fp__h {
    color: var(--text);
  }

  .fp__row:not(.fp__row--on):hover {
    background: var(--bg-hover);
    color: var(--text);
  }

  .fp__chip:not(.fp__chip--on):hover {
    border-color: var(--border-strong);
    background: var(--bg-hover);
    color: var(--text);
  }
}

@media (pointer: coarse) {
  .fp__sum {
    min-height: 44px;
  }

  .fp__row,
  .fp__chip {
    min-height: 44px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .fp__chev {
    transition: none;
  }
}
</style>
