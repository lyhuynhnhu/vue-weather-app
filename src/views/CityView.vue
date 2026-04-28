<template>
  <Suspense>
    <AsyncCity />

    <template #fallback>
      <p>Loading...</p>
    </template>
  </Suspense>
</template>

<script setup>
import { Suspense } from 'vue';
import AsyncCity from '@/components/AsyncCity.vue';
</script>
