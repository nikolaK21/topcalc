<script lang="ts">
  import { CATEGORY_LABEL, elementAt, series, type Category, type ElementInfo } from "./lib/elements";

  let { onInsert }: { onInsert: (element: ElementInfo) => void } = $props();

  let picked = $state<ElementInfo | null>(null);

  const periods = [1, 2, 3, 4, 5, 6, 7];
  const groups = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18];
  const legend: Category[] = [
    "alkali",
    "alkaline",
    "transition",
    "post",
    "metalloid",
    "nonmetal",
    "halogen",
    "noble",
    "lanthanide",
    "actinide",
  ];

  function choose(element: ElementInfo) {
    picked = element;
  }
</script>

<section class="table" aria-label="Periodic table">
  <div class="scroll">
  <div class="grid">
    {#each periods as period (period)}
      {#each groups as group (period + "-" + group)}
        {@const element = elementAt(period, group)}
        {#if element}
          <button
            type="button"
            class="cell {element.category}"
            class:on={picked?.z === element.z}
            style:grid-row={period}
            style:grid-column={group}
            onclick={() => choose(element)}
          >
            <span class="z">{element.z}</span>
            <strong>{element.symbol}</strong>
          </button>
        {/if}
      {/each}
    {/each}
  </div>
  <p class="series-label">Lanthanides</p>
  <div class="series">
    {#each series(8) as element (element.z)}
      <button type="button" class="cell {element.category}" class:on={picked?.z === element.z} onclick={() => choose(element)}>
        <span class="z">{element.z}</span>
        <strong>{element.symbol}</strong>
      </button>
    {/each}
  </div>
  <p class="series-label">Actinides</p>
  <div class="series">
    {#each series(9) as element (element.z)}
      <button type="button" class="cell {element.category}" class:on={picked?.z === element.z} onclick={() => choose(element)}>
        <span class="z">{element.z}</span>
        <strong>{element.symbol}</strong>
      </button>
    {/each}
  </div>
  <div class="legend">
    {#each legend as category (category)}
      <span><i class={category}></i>{CATEGORY_LABEL[category]}</span>
    {/each}
  </div>
  </div>
  {#if picked}
    <div class="detail">
      <div>
        <strong>{picked.name}</strong>
        <span>{picked.symbol} · {CATEGORY_LABEL[picked.category]}</span>
      </div>
      <span>Z {picked.z}</span>
      <span>mass {picked.mass}</span>
      <button type="button" onclick={() => onInsert(picked!)}>Insert mass</button>
    </div>
  {:else}
    <p class="hint">Click an element to see it, then insert its atomic mass into the expression.</p>
  {/if}
</section>

<style>
  .table {
    display: flex;
    flex-direction: column;
    min-height: 0;
    padding: 0 10px 8px;
    user-select: none;
  }
  .scroll {
    flex: 1 1 auto;
    min-height: 0;
    overflow: auto;
  }
  .grid {
    display: grid;
    grid-template-columns: repeat(18, minmax(0, 1fr));
    grid-template-rows: repeat(7, 34px);
    gap: 2px;
  }
  .series {
    display: grid;
    grid-template-columns: repeat(14, minmax(0, 1fr));
    gap: 2px;
    margin-left: 11%;
  }
  .series-label {
    margin: 8px 0 3px 11%;
    color: var(--muted, #8b93a7);
    font-size: 11px;
  }
  .cell {
    border: 0;
    border-radius: 4px;
    min-width: 0;
    height: 34px;
    padding: 1px 0 2px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    color: #1c1c20;
    line-height: 1;
  }
  .cell strong {
    font-size: 12px;
    font-weight: 700;
  }
  .z {
    font-size: 8px;
    opacity: 0.75;
  }
  .cell.on {
    outline: 2px solid var(--text, white);
    outline-offset: -2px;
  }
  .alkali { background: #8eb6ff; }
  .alkaline { background: #8fd0a8; }
  .transition { background: #f0d090; }
  .post { background: #d7b0e8; }
  .metalloid { background: #efb98a; }
  .nonmetal { background: #9fe0d4; }
  .halogen { background: #f7b3c4; }
  .noble { background: #d8c2f5; }
  .lanthanide { background: #f3de9a; }
  .actinide { background: #f3b0b0; }
  .detail {
    flex: none;
    display: flex;
    align-items: center;
    gap: 12px;
    margin-top: 8px;
    font-size: 13px;
  }
  .detail div {
    display: flex;
    flex-direction: column;
    margin-right: auto;
  }
  .detail span {
    color: var(--muted, #b7becc);
  }
  .detail button,
  .hint {
    font-size: 12px;
  }
  .detail button {
    border: 0;
    border-radius: 7px;
    background: var(--accent, #6ea8fe);
    color: #10203a;
    height: 28px;
    padding: 0 10px;
    cursor: pointer;
  }
  .hint {
    flex: none;
    margin: 8px 0 0;
    color: var(--muted, #8b93a7);
  }
  .legend {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 12px;
    margin-top: 8px;
    color: var(--muted, #b7becc);
    font-size: 11px;
  }
  .legend span {
    display: inline-flex;
    align-items: center;
    gap: 4px;
  }
  .legend i {
    width: 10px;
    height: 10px;
    border-radius: 2px;
    display: inline-block;
  }
</style>
