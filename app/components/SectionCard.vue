<script setup lang="ts">
defineProps<{ title: string }>()
</script>

<template>
  <section class="rounded-2xl border border-neutral-200 bg-white p-6 shadow-sm">
    <h2 class="mb-5 flex items-center gap-3 text-lg font-semibold text-neutral-900">
      <span class="h-5 w-1.5 rounded-full bg-neutral-900"></span>
      {{ title }}
    </h2>
    <slot />
  </section>
</template>
