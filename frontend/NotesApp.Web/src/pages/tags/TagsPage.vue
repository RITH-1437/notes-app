<template>
  <div>
    <!-- Header -->
    <div class="mb-6 flex flex-col gap-4 sm:mb-8 md:flex-row md:items-center md:justify-between">
      <div>
        <h1 class="text-2xl font-bold text-gray-900 sm:text-3xl">
          Tags
        </h1>

        <p class="mt-1 sm:mt-2 text-sm text-gray-500 sm:text-base">
          Organize your notes with tags.
        </p>
      </div>

      <button
        class="w-full rounded-xl bg-indigo-600 px-5 py-3 font-medium text-white transition hover:bg-indigo-700 md:w-auto"
        @click="openCreateModal"
      >
        + New Tag
      </button>
    </div>

    <!-- Error -->
    <div
      v-if="store.error"
      class="mb-4 sm:mb-6 rounded-xl border border-red-200 bg-red-50 p-4 text-sm text-red-700"
    >
      {{ store.error }}
    </div>

    <!-- Loading -->
    <div
      v-if="store.loading"
      class="rounded-xl bg-white p-8 text-center shadow-sm sm:p-10"
    >
      Loading tags...
    </div>

    <!-- Empty -->
    <div
      v-else-if="store.tags.length === 0"
      class="rounded-2xl border-2 border-dashed border-gray-300 bg-white p-8 text-center sm:p-12"
    >
      <div class="flex justify-center">
        <TagIcon class="h-12 w-12 text-gray-400 sm:h-16 sm:w-16" />
      </div>

      <h2 class="mt-4 text-xl font-bold text-gray-900 sm:mt-6 sm:text-2xl">
        No tags yet
      </h2>

      <p class="mt-2 text-sm text-gray-500 sm:text-base">
        Create your first tag to organize your notes.
      </p>
    </div>

    <!-- Tags -->
    <div
      v-else
      class="grid grid-cols-1 gap-4 sm:grid-cols-2 sm:gap-6 lg:grid-cols-3"
    >
      <TagCard
        v-for="tag in store.tags"
        :key="tag.id"
        :tag="tag"
        @edit="openEditModal"
        @delete="openDeleteModal"
      />
    </div>

    <!-- Create -->
    <TagFormModal
      :show="showCreateModal"
      mode="create"
      @close="closeCreateModal"
      @saved="refreshTags"
    />

    <!-- Edit -->
    <TagFormModal
      :show="showEditModal"
      mode="edit"
      :tag="selectedTag"
      @close="closeEditModal"
      @saved="refreshTags"
    />

    <!-- Delete -->
    <DeleteTagModal
      :show="showDeleteModal"
      :tag="selectedTag"
      @close="closeDeleteModal"
      @deleted="refreshTags"
    />
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue'

import { TagIcon } from '@heroicons/vue/24/outline'

import { useTagStore } from '@/stores/tag'

import type { Tag } from '@/types/tag'

import TagCard from '@/components/tags/TagCard.vue'
import TagFormModal from '@/components/tags/TagFormModal.vue'
import DeleteTagModal from '@/components/tags/DeleteTagModal.vue'

const store = useTagStore()

const showCreateModal = ref(false)
const showEditModal = ref(false)
const showDeleteModal = ref(false)

const selectedTag = ref<Tag | null>(null)

function openCreateModal() {
  showCreateModal.value = true
}

function closeCreateModal() {
  showCreateModal.value = false
}

function openEditModal(tag: Tag) {
  selectedTag.value = tag
  showEditModal.value = true
}

function closeEditModal() {
  selectedTag.value = null
  showEditModal.value = false
}

function openDeleteModal(tag: Tag) {
  selectedTag.value = tag
  showDeleteModal.value = true
}

function closeDeleteModal() {
  selectedTag.value = null
  showDeleteModal.value = false
}

async function refreshTags() {
  closeCreateModal()
  closeEditModal()
  closeDeleteModal()

  await store.getAll()
}

onMounted(async () => {
  await store.getAll()
})
</script>
