<template>
    <div>
        <article v-for="task in tasks" :key="task.id">
            {{ task.title }}
        </article>
    </div>
</template>

<script setup>
const { data: tasks, error, staturs} = await useFetch('/api/tasks');
</script>