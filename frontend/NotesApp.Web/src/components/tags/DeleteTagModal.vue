<template>
  <Teleport to="body">
    <div
      v-if="show"
      class="fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/50 p-0 sm:p-4"
    >
      <div class="w-full max-w-md rounded-t-2xl rounded-b-none bg-white shadow-xl sm:rounded-2xl sm:rounded-b-2xl">
        <div class="p-4 sm:p-6">
          <div class="flex items-center gap-3">
            <div
              class="flex h-10 w-10 flex-shrink-0 items-center justify-center rounded-full bg-red-100 text-red-600 sm:h-12 sm:w-12"
            >
              <TrashIcon class="h-5 w-5 sm:h-6 sm:w-6" />
            </div>

            <div>
              <h2 class="text-lg font-bold sm:text-xl text-gray-900">
                Delete Tag
              </h2>

              <p class="text-xs text-gray-500 sm:text-sm">
                This action cannot be undone.
              </p>
            </div>
          </div>

          <div class="mt-4 sm:mt-6">
            <p class="text-sm text-gray-700">
              Are you sure you want to delete
              <strong class="font-semibold">
                {{ tag?.name }}
              </strong>
              ?
            </p>
          </div>

          <div class="mt-6 flex flex-col-reverse gap-3 sm:mt-8 sm:flex-row sm:justify-end">
            <button
              type="button"
              class="w-full rounded-xl border border-gray-300 px-5 py-3 text-sm transition hover:bg-gray-100 sm:w-auto"
              @click="close"
            >
              Cancel
            </button>

            <button
              type="button"
              :disabled="loading"
              class="w-full rounded-xl bg-red-600 px-5 py-3 text-sm text-white transition hover:bg-red-700 disabled:opacity-50 sm:w-auto"
              @click="remove"
            >
              {{ loading ? 'Deleting...' : 'Delete' }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import { ref } from 'vue'

import { TrashIcon } from '@heroicons/vue/24/outline'

import { useTagStore } from '@/stores/tag'

import type { Tag } from '@/types/tag'

const props = defineProps<{
  show: boolean
  tag: Tag | null
}>()

const emit = defineEmits<{
  close: []
  deleted: []
}>()

const tagStore = useTagStore()

const loading = ref(false)

function close() {
  emit('close')
}

async function remove() {
  if (!props.tag) return

  loading.value = true

  try {
    await tagStore.remove(props.tag.id)

    emit('deleted')
  } catch {
    // Store handles error toast; keep modal open
  } finally {
    loading.value = false
  }
}
</script>
