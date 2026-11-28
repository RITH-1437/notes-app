<template>
  <div>
    <h2 class="text-xl font-bold text-gray-800 sm:text-2xl">
      Welcome Back
    </h2>

    <p class="mt-2 text-xs text-gray-500 sm:text-sm">
      Sign in to continue to NotesApp.
    </p>

    <form class="mt-6 space-y-4 sm:mt-8 sm:space-y-5" @submit.prevent="handleLogin">
      <div>
        <label for="email" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Email
        </label>

        <input
          id="email"
          v-model="form.email"
          type="email"
          autocomplete="email"
          placeholder="you@example.com"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>

      <div>
        <label for="password" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Password
        </label>

        <div class="relative mt-1">
          <input
            id="password"
            v-model="form.password"
            :type="showPassword ? 'text' : 'password'"
            autocomplete="current-password"
            placeholder="••••••••"
            class="w-full rounded-lg border border-gray-300 px-4 py-3 pr-10 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />

          <button
            type="button"
            aria-label="Toggle password visibility"
            @click="showPassword = !showPassword"
            class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-500"
          >
            {{ showPassword ? '🙈' : '👁️' }}
          </button>
        </div>
      </div>

      <p
        v-if="error"
        role="alert"
        class="rounded-lg bg-red-50 border border-red-200 p-3 text-xs text-red-600 sm:text-sm"
      >
        {{ error }}
      </p>

      <button
        type="submit"
        :disabled="auth.loading"
        class="w-full rounded-lg bg-indigo-600 py-3 text-sm font-semibold text-white transition hover:bg-indigo-700 disabled:opacity-50"
      >
        {{ auth.loading ? 'Signing In...' : 'Login' }}
      </button>
    </form>

    <p class="mt-6 text-center text-xs text-gray-500 sm:text-sm">
      Don't have an account?

      <RouterLink
        to="/register"
        class="font-semibold text-indigo-600 hover:underline"
      >
        Register
      </RouterLink>
    </p>
  </div>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

import { useAuthStore } from '@/stores/auth'
import { getApiErrorMessage } from '@/utils/api-error'
import { toast } from 'vue-sonner'

const router = useRouter()
const auth = useAuthStore()

const showPassword = ref(false)
const error = ref('')

const form = reactive({
  email: '',
  password: ''
})

onMounted(() => {
  const notification = sessionStorage.getItem('authNotification')

  if (notification) {
    sessionStorage.removeItem('authNotification')

    toast.warning(notification)
  }
})

async function handleLogin() {
  error.value = ''

  try {
    await auth.login(form)

    await router.push('/')
  } catch (err) {
    error.value = getApiErrorMessage(err, 'Unable to sign in. Please try again.')
  }
}
</script>
