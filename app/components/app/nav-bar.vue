<script setup lang="ts">
import { NuxtLink } from '#components';

</script>

<template>
    <nav class="container">
            <ul>
                <NuxtLink to="/">
                    <strong>Task App</strong>
                </NuxtLink>
            </ul>
            <ul>
                <NuxtLink :to="{ name: 'create' }">Create Task</NuxtLink>
            </ul>
        </nav>
</template>