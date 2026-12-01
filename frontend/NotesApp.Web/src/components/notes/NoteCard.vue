<template>
  <div
    class="rounded-2xl border border-gray-200 bg-white p-4 shadow-sm transition duration-200 hover:-translate-y-1 hover:shadow-lg sm:p-6"
  >
    <div class="flex items-start justify-between">
      <div>
        <h3 class="text-base font-semibold text-purple-700 sm:text-lg">
          {{ note.title }}
        </h3>

        <span
          v-if="note.tagName"
          class="mt-2 inline-flex rounded-full bg-indigo-100 px-2 py-0.5 text-xs font-medium text-indigo-700 sm:px-3 sm:py-1"
        >
          {{ note.tagName }}
        </span>
      </div>
    </div>

    <p class="mt-3 min-h-[60px] whitespace-pre-line text-xs text-gray-600 sm:mt-4 sm:min-h-[72px] sm:text-sm">
      {{ note.content }}
    </p>

    <div class="mt-4 flex flex-wrap gap-2 sm:mt-6">
      <button
        type="button"
        class="min-h-[44px] sm:min-h-0 rounded-lg bg-blue-50 px-3 py-2 text-xs font-medium text-blue-700 transition hover:bg-blue-100 sm:text-sm"
        @click="emit('edit', note)"
      >
        Edit
      </button>

      <button
        type="button"
        class="min-h-[44px] sm:min-h-0 rounded-lg bg-red-50 px-3 py-2 text-xs font-medium text-red-700 transition hover:bg-red-100 sm:text-sm"
        @click="emit('delete', note)"
      >
        Delete
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { Note } from '@/types/note'

defineProps<{
  note: Note
}>()

const emit = defineEmits<{
  edit: [note: Note]
  delete: [note: Note]
}>()
</script>
