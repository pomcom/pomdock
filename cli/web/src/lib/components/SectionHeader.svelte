<script lang="ts">
  import type { Snippet } from 'svelte';
  let { title, description, children }: { title: string; description?: string; children?: Snippet } = $props();
</script>
<div class="section-header">
  <div class="identity"><h2>{title}</h2>{#if description}<p>{description}</p>{/if}</div>
  {#if children}<div class="actions">{@render children()}</div>{/if}
</div>
<style>
  .section-header { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }.identity { flex: 1; min-width: 0; }
  h2 { margin: 0; font-size: 1rem; }p { color: var(--pd-text-muted); margin: 4px 0 0; font-size: .8125rem; }
  .actions { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; }
</style>
