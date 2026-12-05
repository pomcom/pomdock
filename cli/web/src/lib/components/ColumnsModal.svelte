<script lang="ts">
  import Modal from './Modal.svelte';
  import { COLUMNS } from '../tracker';

  let { hidden, onchange, onclose }: {
    hidden: string[];
    onchange: (hidden: string[]) => void;
    onclose: () => void;
  } = $props();

  const optional = COLUMNS.filter((c) => c.optional);

  function toggle(key: string, on: boolean) {
    onchange(on ? hidden.filter((k) => k !== key) : [...hidden, key]);
  }
</script>

<Modal title="Columns" {onclose}>
  <p>Pick the columns for this sheet. The choice drives both the grid and the exported TSV.</p>
  <div class="presets">
    <button class="sm" onclick={() => onchange(['mitre'])}>Tester sheet</button>
    <button class="sm" onclick={() => onchange(['tester'])}>MITRE sheet</button>
    <button class="sm" onclick={() => onchange([])}>Both</button>
  </div>
  {#each optional as c (c.key)}
    <label class="row">
      <input type="checkbox" checked={!hidden.includes(c.key)} onchange={(e) => toggle(c.key, e.currentTarget.checked)} />
      {c.header}
    </label>
  {/each}
</Modal>

<style>
  p { color: var(--pd-text-muted); margin: 0 0 16px; font-size: .8125rem; }
  .presets { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
  .row {
    display: flex; gap: 12px; align-items: center; padding: 10px 12px; margin-top: 6px; color: var(--pd-text);
    background: var(--pd-field); border-radius: 10px; cursor: pointer;
  }
  .row:hover { background: var(--pd-hover); }
</style>
