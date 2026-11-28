<template>
  <RouterLink
    :to="to"
    class="flex items-center justify-between rounded-2xl border border-gray-200 bg-white p-4 shadow-sm transition hover:-translate-y-1 hover:shadow-md sm:p-5"
  >
    <div>
      <h3 class="text-base font-semibold sm:text-lg">
        {{ title }}
      </h3>

      <p class="mt-1 text-xs text-gray-500 sm:text-sm">
        {{ description }}
      </p>
    </div>

    <div
      class="flex h-10 w-10 items-center justify-center rounded-xl bg-indigo-100 text-xl sm:h-14 sm:w-14 sm:text-2xl"
    >
      <slot />
    </div>
  </RouterLink>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  description: string
  to: string
}>()
</script>
