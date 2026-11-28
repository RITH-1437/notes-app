<template>
  <div class="min-h-screen bg-gray-100 flex items-center justify-center p-4 sm:p-6">
    <div class="w-full max-w-sm sm:max-w-md">
      <div class="mb-6 text-center sm:mb-8">
        <h1 class="flex items-center justify-center gap-2 text-3xl font-bold text-indigo-600 sm:gap-3 sm:text-4xl">
          <DocumentTextIcon class="h-8 w-8 sm:h-10 sm:w-10" />
          NotesApp
        </h1>

        <p class="mt-2 text-sm text-gray-500 sm:text-base">
          Organize your notes effortlessly.
        </p>
      </div>

      <div class="rounded-2xl bg-white p-5 shadow-xl sm:p-8">
        <RouterView />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { DocumentTextIcon } from '@heroicons/vue/24/outline'
</script>
