<script lang="ts">
  import type { Snippet } from 'svelte';
  let { title, message, kind = 'empty', children }: { title: string; message?: string; kind?: 'empty' | 'loading' | 'error'; children?: Snippet } = $props();
</script>
<div class="state-panel" class:error={kind === 'error'} role={kind === 'error' ? 'alert' : 'status'} aria-busy={kind === 'loading'}>
  <strong>{title}</strong>
  {#if message}<p>{message}</p>{/if}
  {#if children}<div class="actions">{@render children()}</div>{/if}
</div>
<style>
  .state-panel { padding: 40px 24px; color: var(--pd-text-muted); text-align: center; overflow-wrap: anywhere; }
  strong { display: block; color: var(--pd-text); font: 600 1rem/1.5 var(--pd-heading); }
  p { margin: 8px auto 0; max-width: 52ch; }.actions { display: flex; justify-content: center; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
  .error strong { color: var(--pd-danger); }
</style>
