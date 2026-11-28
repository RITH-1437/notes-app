<template>
  <aside
    class="fixed inset-y-0 left-0 z-50 flex h-screen w-64 -translate-x-full flex-col border-r border-gray-200 bg-white transition-transform duration-200 lg:translate-x-0"
    :class="{ 'translate-x-0': open }"
  >
    <div class="flex items-center justify-between border-b border-gray-200 p-4 lg:hidden">
      <AppLogo />

      <button
        type="button"
        aria-label="Close menu"
        class="rounded-lg p-1 transition-colors hover:bg-gray-100"
        @click="$emit('close')"
      >
        <XMarkIcon class="h-6 w-6 text-gray-500" />
      </button>
    </div>

    <div class="hidden border-b border-gray-200 p-6 lg:block">
      <AppLogo />
    </div>

    <nav class="flex-1 space-y-2 p-4">
      <RouterLink
        to="/"
        class="flex items-center gap-3 rounded-xl px-4 py-3 transition hover:bg-indigo-50"
        active-class="bg-indigo-100 text-indigo-600"
        @click="$emit('close')"
      >
        <HomeIcon class="h-5 w-5" />
        Dashboard
      </RouterLink>

      <RouterLink
        to="/notes"
        class="flex items-center gap-3 rounded-xl px-4 py-3 transition hover:bg-indigo-50"
        active-class="bg-indigo-100 text-indigo-600"
        @click="$emit('close')"
      >
        <DocumentTextIcon class="h-5 w-5" />
        Notes
      </RouterLink>

      <RouterLink
        to="/tags"
        class="flex items-center gap-3 rounded-xl px-4 py-3 transition hover:bg-indigo-50"
        active-class="bg-indigo-100 text-indigo-600"
        @click="$emit('close')"
      >
        <TagIcon class="h-5 w-5" />
        Tags
      </RouterLink>
    </nav>
  </aside>
</template>

<script setup lang="ts">
import { XMarkIcon } from '@heroicons/vue/24/outline'
import AppLogo from './AppLogo.vue'

import {
  HomeIcon,
  DocumentTextIcon,
  TagIcon
} from '@heroicons/vue/24/outline'

defineProps<{
  open: boolean
}>()

defineEmits<{
  close: []
}>()
</script>
