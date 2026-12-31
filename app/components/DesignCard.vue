<script setup lang="ts">
import type { DesignItem } from '~/types';

const props = defineProps<{ item: DesignItem; eager?: boolean }>();
const emit = defineEmits<{ copied: [name: string, ok: boolean] }>();

const num = computed(() => props.item.id.split('-')[0]);
const href = computed(() => `/design/${props.item.id}/`);
const demoHref = computed(() => `/data/demos/${props.item.id}.html`);
const state = ref<'idle' | 'busy' | 'done'>('idle');
let timer: ReturnType<typeof setTimeout> | undefined;

async function copy() {
  if (state.value === 'busy') return;
  state.value = 'busy';
  const ok = await copyFrom(async () => {
    const [common, theme] = await Promise.all([fetchCommonPrompt(), fetchPrompt(props.item.id)]);
    if (!theme) return '';
    return common ? `${common.trim()}\n\n---\n\n${theme.trim()}\n` : theme;
  });
  state.value = ok ? 'done' : 'idle';
  emit('copied', props.item.name, ok);
  clearTimeout(timer);
  if (ok) timer = setTimeout(() => (state.value = 'idle'), 1800);
}

onBeforeUnmount(() => clearTimeout(timer));
</script>

<template>
  <article class="cd">
    <div class="cd__shot">
      <img
        v-if="item.hasThumb"
        :src="`/data/thumbs/${item.id}.jpg`"
        alt=""
        width="480"
        height="300"
        :loading="eager ? 'eager' : 'lazy'"
        :fetchpriority="eager ? 'high' : 'auto'"
        decoding="async"
      />
      <span v-else class="cd__noshot mono">Preview pending</span>
    </div>

    <div class="cd__body">
      <div class="cd__meta mono">
        <span class="cd__num">#{{ num }}</span>
        <span class="cd__era">{{ item.era || 'Timeless' }}</span>
      </div>

      <h3 class="cd__name">
        <NuxtLink :to="href" class="cd__link" prefetch-on="interaction">{{ item.name }}</NuxtLink>
      </h3>

      <div class="cd__foot">
        <span class="cd__cat">{{ item.category }}</span>

        <div class="cd__actions">
          <a
            v-if="item.hasDemo"
            :href="demoHref"
            target="_blank"
            rel="noopener"
            class="cd__demo"
            :aria-label="`Open live demo for ${item.name}`"
            title="Open live demo"
          >
            <span class="material-symbols-rounded" aria-hidden="true">open_in_new</span>
          </a>

          <button
            type="button"
            class="cd__copy"
            :class="{ 'cd__copy--done': state === 'done' }"
            :aria-label="`Copy full prompt for ${item.name}`"
            :aria-busy="state === 'busy'"
            :disabled="!item.ready"
            @click="copy"
          >
            <span class="material-symbols-rounded" aria-hidden="true">{{ state === 'done' ? 'check' : 'content_copy' }}</span>
            <span class="cd__copytxt">{{ state === 'done' ? 'Copied' : 'Copy' }}</span>
          </button>
        </div>
      </div>
    </div>
  </article>
</template>

<style scoped>
.cd {
  container-type: inline-size;
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 4px;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  background: var(--bg-raised);
  transition:
    border-color var(--transition-fast),
    box-shadow var(--transition-normal),
    transform var(--transition-fast),
    opacity 220ms var(--ease-out);
}

@starting-style {
  .cd {
    opacity: 0;
  }
}

.cd:has(.cd__link:focus-visible) {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.cd__shot {
  position: relative;
  display: grid;
  place-items: center;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-radius: var(--radius-md);
  background: var(--bg-muted);
}

.cd__shot::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  box-shadow: inset 0 0 0 1px var(--inset-hairline);
  pointer-events: none;
}

.cd__shot img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top;
  transition: transform 280ms var(--ease-out);
}

.cd__noshot {
  font-size: 0.75rem;
  color: var(--text-faint);
}

.cd__body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 0.75rem 0.625rem 0.5rem;
}

.cd__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  font-size: 0.75rem;
  color: var(--text-faint);
}

.cd__num {
  flex-shrink: 0;
}

.cd__era {
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.cd__name {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: -0.015em;
  text-wrap: balance;
  overflow-wrap: anywhere;
}

.cd__link {
  color: var(--text);
  text-decoration: none;
}

.cd__link:focus-visible {
  outline: none;
}

.cd__link::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
}

.cd__foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-top: auto;
  padding-top: 0.625rem;
}

.cd__cat {
  min-width: 0;
  font-size: 0.8125rem;
  color: var(--text-dim);
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.cd__actions {
  position: relative;
  z-index: 1;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 0.375rem;
}

.cd__demo {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg);
  color: var(--text-dim);
  text-decoration: none;
  transition:
    background-color var(--transition-fast),
    border-color var(--transition-fast),
    color var(--transition-fast),
    transform var(--transition-fast);
}

.cd__demo .material-symbols-rounded {
  font-size: 17px;
}

.cd__copy {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.3125rem;
  min-width: 34px;
  height: 34px;
  padding: 0 0.625rem;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--text);
  background: var(--bg);
  transition:
    background-color var(--transition-fast),
    color var(--transition-fast),
    border-color var(--transition-fast),
    transform var(--transition-fast);
}

.cd__copy .material-symbols-rounded {
  font-size: 16px;
}

.cd__copy--done {
  background: var(--success);
  border-color: var(--success);
  color: var(--success-ink);
}

.cd__copy[aria-busy='true'] {
  cursor: progress;
}

.cd__demo:active,
.cd__copy:not(:disabled):active {
  transform: scale(0.96);
}

@media (hover: hover) and (pointer: fine) {
  .cd:hover {
    border-color: var(--border-strong);
    box-shadow: 0 12px 28px -16px var(--shadow-card);
    transform: translateY(-2px);
  }

  .cd:hover .cd__shot img {
    transform: scale(1.03);
  }

  .cd__demo:hover {
    background: var(--bg-hover);
    border-color: var(--border-ui);
    color: var(--text);
  }

  .cd__copy:not(:disabled):not(.cd__copy--done):hover {
    background: var(--accent);
    border-color: var(--accent);
    color: var(--accent-ink);
  }
}

@media (pointer: coarse) {
  .cd__demo {
    width: 44px;
    height: 44px;
  }

  .cd__copy {
    min-width: 44px;
    height: 44px;
    padding: 0 0.75rem;
  }
}

@container (max-width: 240px) {
  .cd__body {
    padding: 0.625rem 0.5rem 0.375rem;
  }

  .cd__name {
    font-size: 0.9375rem;
  }

  .cd__era,
  .cd__copytxt {
    display: none;
  }

  .cd__copy {
    padding: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .cd {
    transition:
      border-color var(--transition-fast),
      opacity 200ms ease-out;
  }

  .cd__shot img,
  .cd__demo,
  .cd__copy {
    transition: none;
  }

  .cd:hover,
  .cd:hover .cd__shot img,
  .cd__demo:active,
  .cd__copy:not(:disabled):active {
    transform: none;
  }
}

@media (prefers-contrast: more) {
  .cd {
    border-color: var(--border-ui);
  }
}
</style>
