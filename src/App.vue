<script setup lang="ts">
import BCComponent from './BC.vue'
</script>

<template>
  <main class="p-4">
    <h1 class="text-2xl font-bold">BroadcastChannel!</h1>

    <div class="mt-6 flex gap-6">
      <BCComponent />
      <BCComponent />
      <BCComponent />
    </div>
  </main>
</template>

<style scoped></style>
