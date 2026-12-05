<script lang="ts">
  import type { Snippet } from 'svelte';
  import Icon from './Icon.svelte';
  let { id, label, placeholder = 'Search…', value = $bindable(''), disabled = false, inputRef = $bindable(), oninput, onkeydown, children }: {
    id?: string; label: string; placeholder?: string; value?: string; disabled?: boolean;
    inputRef?: HTMLInputElement; oninput?: (event: Event) => void; onkeydown?: (event: KeyboardEvent) => void; children?: Snippet;
  } = $props();
</script>
<div class="search-field" class:disabled>
  <Icon name="search" size={16} />
  <input {id} aria-label={label} {placeholder} {disabled} bind:this={inputRef} bind:value {oninput} {onkeydown} type="search" autocomplete="off" spellcheck="false" />
  {#if children}{@render children()}{/if}
</div>
<style>
  .search-field { display: flex; align-items: center; gap: 8px; min-width: 0; min-height: var(--pd-control-height); padding: 0 10px; background: var(--pd-field); border: 1px solid var(--pd-field-border); border-radius: var(--pd-radius); color: var(--pd-text-muted); }
  .search-field:hover:not(.disabled) { border-color: var(--pd-control-border); }
  .search-field:focus-within { border-color: var(--pd-accent); outline: 2px solid var(--pd-accent); outline-offset: 2px; }
  input { flex: 1; width: 100%; padding: 6px 0; border: 0; border-radius: 0; background: transparent; outline: none; box-shadow: none; }
  input:focus-visible { outline: none; }.disabled { opacity: .55; }
</style>
