<template>
  <div
    class="rounded-2xl border border-gray-200 bg-white p-4 shadow-sm transition duration-200 hover:-translate-y-1 hover:shadow-lg sm:p-6"
  >
    <div class="flex items-center justify-between">
      <div>
        <p class="text-xs text-gray-500 sm:text-sm">
          {{ title }}
        </p>

        <h2 class="mt-1 text-2xl font-bold sm:mt-2 sm:text-3xl">
          {{ value }}
        </h2>
      </div>

      <div
        class="flex h-10 w-10 items-center justify-center rounded-xl bg-indigo-100 sm:h-12 sm:w-12"
      >
        <slot />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  value: string | number
}>()
</script>
