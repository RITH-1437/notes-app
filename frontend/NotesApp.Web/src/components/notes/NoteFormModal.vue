<template>
  <Teleport to="body">
    <div
      v-if="show"
      role="dialog"
      aria-modal="true"
      aria-labelledby="note-modal-title"
      class="fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/50 p-0 sm:p-4"
    >
      <div class="w-full max-w-xl rounded-t-2xl rounded-b-none bg-white shadow-xl sm:rounded-2xl sm:rounded-b-2xl max-h-[90vh] overflow-y-auto">
        <div class="sticky top-0 z-10 flex items-center justify-between bg-white px-4 py-4 sm:px-6 sm:py-6">
          <h2 id="note-modal-title" class="text-lg font-bold sm:text-2xl">
            {{ mode === 'create' ? 'Create Note' : 'Edit Note' }}
          </h2>

          <button
            type="button"
            aria-label="Close modal"
            class="flex min-h-[44px] min-w-[44px] flex-shrink-0 items-center justify-center rounded-lg p-1 text-gray-500 transition hover:bg-gray-100 hover:text-gray-700"
            @click="close"
          >
            <XMarkIcon class="h-5 w-5 sm:h-6 sm:w-6" aria-hidden="true" />
          </button>
        </div>

        <form
          class="space-y-4 px-4 pb-4 sm:space-y-5 sm:px-6 sm:pb-6"
          @submit.prevent="submit"
        >
          <div>
            <label for="noteTitle" class="mb-2 block text-sm font-medium">
              Title
            </label>

            <input
              id="noteTitle"
              v-model="form.title"
              type="text"
              class="w-full rounded-xl border border-gray-300 px-4 py-3 text-sm transition focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/40"
              placeholder="Enter note title"
              autocomplete="off"
              required
            />
          </div>

          <div>
            <label for="noteContent" class="mb-2 block text-sm font-medium">
              Content
            </label>

            <textarea
              id="noteContent"
              v-model="form.content"
              rows="6"
              class="w-full rounded-xl border border-gray-300 px-4 py-3 text-sm transition focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/40"
              placeholder="Write your note..."
              required
            />
          </div>

          <div>
            <label for="noteTag" class="mb-2 block text-sm font-medium">
              Tag
            </label>

            <select
              id="noteTag"
              v-model="form.tagId"
              class="w-full rounded-xl border border-gray-300 px-4 py-3 text-sm transition focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/40"
            >
              <option value="">
                No Tag
              </option>

              <option
                v-for="tag in tagStore.tags"
                :key="tag.id"
                :value="tag.id"
              >
                {{ tag.name }}
              </option>
            </select>
          </div>

          <div class="flex flex-col-reverse gap-3 pt-2 sm:flex-row sm:justify-end">
            <button
              type="button"
              class="w-full rounded-xl border border-gray-300 px-5 py-3 text-sm transition hover:bg-gray-100 sm:w-auto"
              @click="close"
            >
              Cancel
            </button>

            <button
              type="submit"
              :disabled="saving"
              class="w-full rounded-xl bg-indigo-600 px-5 py-3 text-sm text-white transition hover:bg-indigo-700 disabled:cursor-not-allowed disabled:opacity-50 sm:w-auto"
            >
              {{ saving
                ? 'Saving...'
                : mode === 'create'
                  ? 'Create Note'
                  : 'Update Note'
              }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import { reactive, ref, watch } from 'vue'

import { XMarkIcon } from '@heroicons/vue/24/outline'

import { useNoteStore } from '@/stores/note'
import { useTagStore } from '@/stores/tag'

import type { Note } from '@/types/note'

const props = defineProps<{
  show: boolean
  mode: 'create' | 'edit'
  note?: Note | null
}>()

const emit = defineEmits<{
  close: []
  saved: []
}>()

const noteStore = useNoteStore()
const tagStore = useTagStore()

const saving = ref(false)

const form = reactive({
  title: '',
  content: '',
  tagId: ''
})

watch(
  () => props.show,
  async (visible) => {
    if (!visible) return

    if (props.mode === 'edit' && props.note) {
      form.title = props.note.title
      form.content = props.note.content
      form.tagId = props.note.tagId ?? ''
    } else {
      resetForm()
    }
  }
)

function resetForm() {
  form.title = ''
  form.content = ''
  form.tagId = ''
}

function close() {
  resetForm()
  emit('close')
}

async function submit() {
  saving.value = true

  try {
    if (props.mode === 'create') {
      await noteStore.create({
        title: form.title,
        content: form.content,
        tagId: form.tagId || null
      })
    } else if (props.note) {
      await noteStore.update(props.note.id, {
        title: form.title,
        content: form.content,
        tagId: form.tagId || null
      })
    }

    resetForm()
    emit('saved')
  } catch {
    // Store handles error toast; keep modal open with user's input
  } finally {
    saving.value = false
  }
}
</script>
