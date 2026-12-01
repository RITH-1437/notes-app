<template>
  <div class="flex min-h-screen bg-gray-100">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-3 focus:left-3 focus:z-[60] focus:rounded-lg focus:bg-indigo-600 focus:px-4 focus:py-2 focus:text-sm focus:font-semibold focus:text-white focus:shadow-lg"
    >
      Skip to main content
    </a>

    <AppSidebar
      :open="sidebarOpen"
      @close="sidebarOpen = false"
    />

    <div
      class="flex min-w-0 flex-1 flex-col transition-all duration-200 lg:pl-64"
      :class="{ 'pl-0': !sidebarOpen }"
    >
      <AppHeader @toggle-sidebar="toggleSidebar" />

      <main id="main-content" tabindex="-1" class="flex-1 p-4 sm:p-6 focus:outline-none">
        <RouterView />
      </main>
    </div>

    <div
      v-if="sidebarOpen"
      aria-hidden="true"
      class="fixed inset-0 z-40 bg-black/50 lg:hidden"
      @click="sidebarOpen = false"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

import AppHeader from '@/components/layout/AppHeader.vue'
import AppSidebar from '@/components/layout/AppSidebar.vue'

const sidebarOpen = ref(false)

function toggleSidebar() {
  sidebarOpen.value = !sidebarOpen.value
}
</script>
