<script lang="ts">
  import TaskItem from './TaskItem.svelte';

  let tasks = [
    { id: 1, title: 'idk taak', done: false },
    { id: 2, title: 'Snacken', done: true },
    { id: 3, title: 'werk maken', done: false }
  ];

function markTaskComplete(event: CustomEvent) {
    const id = event.detail.id;

    tasks = tasks.map(t =>
      t.id === id ? { ...t, done: true } : t
    );
}
</script>

<div>
  <h2 class="text-xl font-bold mb-3">Mijn Taken</h2>

  {#if tasks.filter(t => !t.done).length > 0}
    {#each tasks.filter(t => !t.done) as task}
      <TaskItem id={task.id} title={task.title} done={task.done} on:complete={markTaskComplete}/>
    {/each}
  {:else}
    <p>No open tasks</p>
  {/if}
</div>
