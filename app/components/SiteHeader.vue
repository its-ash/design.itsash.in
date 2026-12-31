<script setup lang="ts">
const props = withDefaults(defineProps<{ search?: boolean; count?: string }>(), { search: true, count: '' });
const { theme, toggle } = useTheme();
const q = ref('');
const field = useTemplateRef<HTMLInputElement>('field');

const submit = () => {
  const v = q.value.trim().slice(0, 80);
  navigateTo({ path: '/', query: v ? { q: v } : {} });
};

const typing = (t: EventTarget | null) =>
  t instanceof HTMLElement && (t.isContentEditable || /^(INPUT|TEXTAREA|SELECT)$/.test(t.tagName));

const onKey = (e: KeyboardEvent) => {
  if (!props.search || !field.value) return;
  if ((e.key === '/' && !typing(e.target)) || (e.key.toLowerCase() === 'k' && (e.metaKey || e.ctrlKey))) {
    e.preventDefault();
    field.value.focus();
    field.value.select();
  }
};

onMounted(() => window.addEventListener('keydown', onKey));
onBeforeUnmount(() => window.removeEventListener('keydown', onKey));
</script>

<template>
  <header class="hd">
    <div class="hd__inner">
      <div class="hd__left">
        <NuxtLink to="/" class="hd__brand" aria-label="design-x, library home">
          <img class="hd__mark" src="/favicon.svg" width="22" height="22" alt="" />
          <span class="hd__word">design-x</span>
        </NuxtLink>
        <span v-if="count" class="hd__count mono">{{ count }} styles</span>
      </div>

      <form v-if="search" class="hd__search" role="search" @submit.prevent="submit">
        <label for="hd-q" class="sr-only">Search the library</label>
        <span class="material-symbols-rounded hd__icon" aria-hidden="true">search</span>
        <input
          id="hd-q"
          ref="field"
          v-model="q"
          class="hd__input"
          type="search"
          placeholder="Search styles"
          autocomplete="off"
          maxlength="80"
          enterkeyhint="search"
        />
        <kbd class="hd__kbd mono" aria-hidden="true">/</kbd>
      </form>

      <div class="hd__actions">
        <button
          class="hd__mode"
          type="button"
          :aria-label="theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
          :aria-pressed="theme === 'dark'"
          data-allow-mismatch="attribute"
          @click="toggle"
        >
          <span class="material-symbols-rounded hd__sun" aria-hidden="true">light_mode</span>
          <span class="material-symbols-rounded hd__moon" aria-hidden="true">dark_mode</span>
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.hd {
  width: 100%;
  border-bottom: 1px solid var(--border);
  background: var(--bg-raised);
}

.hd__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  max-width: 1680px;
  height: 56px;
  margin: 0 auto;
  padding: 0 clamp(1rem, 3vw, 2rem);
}

.hd__left {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-width: 0;
}

.hd__brand {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 44px;
  text-decoration: none;
  color: var(--text);
}

.hd__mark {
  display: block;
  width: 22px;
  height: 22px;
  border-radius: var(--radius-xs);
}

.hd__word {
  font-family: var(--font-display);
  font-size: 1.0625rem;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.025em;
}

.hd__count {
  display: inline-flex;
  align-items: center;
  height: 24px;
  padding: 0 0.5rem;
  border: 1px solid var(--border);
  border-radius: var(--radius-pill);
  background: var(--bg-muted);
  font-size: 0.75rem;
  color: var(--text-dim);
  white-space: nowrap;
}

.hd__search {
  flex: 0 1 24rem;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  height: 38px;
  padding: 0 0.375rem 0 0.75rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg);
  transition:
    border-color var(--transition-fast),
    background-color var(--transition-fast);
}

.hd__search:focus-within {
  border-color: var(--accent);
  background: var(--bg-raised);
  outline: 2px solid var(--accent-soft);
  outline-offset: 0;
}

.hd__icon {
  font-size: 18px;
  color: var(--text-faint);
}

.hd__input {
  flex: 1;
  min-width: 0;
  height: 100%;
  border: 0;
  background: none;
  font-size: 0.875rem;
}

.hd__input:focus {
  outline: none;
}

.hd__input::placeholder {
  color: var(--text-faint);
}

.hd__input::-webkit-search-cancel-button {
  appearance: none;
}

.hd__kbd {
  display: grid;
  place-items: center;
  min-width: 1.375rem;
  height: 1.375rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  background: var(--bg-raised);
  font-size: 0.75rem;
  color: var(--text-faint);
}

.hd__actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-shrink: 0;
}

.hd__mode {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg);
  color: var(--text);
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    transform var(--transition-fast);
}

.hd__mode .material-symbols-rounded {
  font-size: 19px;
}

.hd__sun {
  display: none;
}

html[data-theme='dark'] .hd__sun {
  display: block;
}

html[data-theme='dark'] .hd__moon {
  display: none;
}

@media (prefers-color-scheme: dark) {
  html:not([data-theme='light']) .hd__sun {
    display: block;
  }

  html:not([data-theme='light']) .hd__moon {
    display: none;
  }
}

@media (hover: hover) and (pointer: fine) {
  .hd__mode:hover {
    background: var(--bg-hover);
    border-color: var(--border-ui);
  }
}

.hd__mode:active {
  transform: scale(0.96);
}

@media (pointer: coarse) {
  .hd__mode {
    width: 44px;
    height: 44px;
  }

  .hd__search {
    height: 44px;
  }

  .hd__input {
    font-size: 1rem;
  }
}

@media (max-width: 640px) {
  .hd__inner {
    gap: 0.5rem;
  }

  .hd__kbd,
  .hd__count {
    display: none;
  }

  .hd__search {
    flex-basis: 12rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hd__mode:active {
    transform: none;
  }
}
</style>
