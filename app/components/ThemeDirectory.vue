<script setup lang="ts">
defineProps<{ total: string; groups: { label: string; items: { id: string; name: string; num: string }[] }[] }>();
</script>

<template>
  <section class="dir" aria-labelledby="dir-h">
    <div class="dir__head">
      <h2 id="dir-h" class="dir__title">Full directory</h2>
      <p class="dir__sub">All {{ total }} styles organized by category. Expand any group to browse titles.</p>
    </div>
    <div class="dir__cols">
      <details v-for="g in groups" :key="g.label" class="dir__grp">
        <summary class="dir__sum">
          <span>{{ g.label }}</span>
          <span class="dir__n mono">{{ g.items.length }}</span>
        </summary>
        <ol class="dir__list">
          <li v-for="i in g.items" :key="i.id">
            <a :href="`/design/${i.id}/`" class="dir__link">
              <span class="dir__num mono">{{ i.num }}</span>
              <span class="dir__name">{{ i.name }}</span>
            </a>
          </li>
        </ol>
      </details>
    </div>
  </section>
</template>

<style scoped>
.dir {
  display: grid;
  gap: 1.5rem;
  margin-top: 3rem;
  padding: 2.5rem 0 1rem;
  border-top: 1px solid var(--border);
}

.dir__title {
  font-family: var(--font-display);
  font-size: clamp(1.375rem, 2.4vw, 1.75rem);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -0.025em;
}

.dir__sub {
  margin-top: 0.375rem;
  font-size: 0.9375rem;
  color: var(--text-dim);
}

.dir__cols {
  columns: 3 18rem;
  column-gap: 2rem;
}

.dir__grp {
  break-inside: avoid;
  border-bottom: 1px solid var(--border);
}

.dir__sum {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  min-height: 48px;
  cursor: pointer;
  list-style: none;
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--text);
}

.dir__sum::-webkit-details-marker {
  display: none;
}

.dir__sum::after {
  content: '+';
  font-family: var(--font-mono);
  color: var(--text-faint);
  order: 3;
}

.dir__grp[open] > .dir__sum::after {
  content: '-';
}

.dir__n {
  margin-left: auto;
  font-size: 0.75rem;
  color: var(--text-faint);
}

.dir__list {
  list-style: none;
  padding: 0 0 1rem;
  display: grid;
  gap: 0.125rem;
}

.dir__link {
  display: flex;
  align-items: baseline;
  gap: 0.625rem;
  padding: 0.25rem 0;
  font-size: 0.875rem;
  color: var(--text-dim);
  text-decoration: none;
  transition: color var(--transition-fast);
}

.dir__num {
  min-width: 2.5rem;
  font-size: 0.75rem;
  color: var(--text-faint);
}

.dir__name {
  min-width: 0;
  overflow-wrap: anywhere;
}

@media (hover: hover) and (pointer: fine) {
  .dir__link:hover {
    color: var(--accent);
    text-decoration: underline;
    text-underline-offset: 3px;
  }
}
</style>
