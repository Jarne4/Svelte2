<script>
  import { createEventDispatcher } from 'svelte';
  
  let { id, title, done = false } = $props();
  $inspect({ id, title, done });

const dispatch = createEventDispatcher();

function markDone() {
    dispatch('complete', { id });
}
</script>

<div class="p-3 border rounded mb-2">
  <p class="font-semibold">{title}</p>

  {#if done}
    <span class="text-green-600 text-sm">Done</span>
  {:else}
    <span class="text-red-600 text-sm">Needs to be done</span>
  {/if}

  {#if !done}
    <button class="px-3 py-1 bg-blue-600 text-white rounded mt-2" on:click={markDone}>
      Mark as done
    </button>
  {/if}
</div>