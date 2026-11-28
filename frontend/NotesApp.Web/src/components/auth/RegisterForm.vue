<template>
  <div>
    <h2 class="text-xl font-bold text-gray-800 sm:text-2xl">
      Create Account
    </h2>

    <p class="mt-2 text-xs text-gray-500 sm:text-sm">
      Join NotesApp today.
    </p>

    <form class="mt-6 space-y-4 sm:mt-8 sm:space-y-5" @submit.prevent="handleRegister">
      <div>
        <label for="fullName" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Full Name
        </label>

        <input
          id="fullName"
          v-model="form.fullName"
          type="text"
          autocomplete="name"
          placeholder="Full Name"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>

      <div>
        <label for="username" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Username
        </label>

        <input
          id="username"
          v-model="form.username"
          type="text"
          autocomplete="username"
          placeholder="Username"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>

      <div>
        <label for="registerEmail" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Email
        </label>

        <input
          id="registerEmail"
          v-model="form.email"
          type="email"
          autocomplete="email"
          placeholder="Email"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>

      <div class="relative">
        <label for="registerPassword" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Password
        </label>

        <input
          id="registerPassword"
          v-model="form.password"
          :type="showPassword ? 'text' : 'password'"
          autocomplete="new-password"
          placeholder="Password"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 pr-10 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />

        <button
          type="button"
          aria-label="Toggle password visibility"
          class="absolute right-3 top-[2.1rem] -translate-y-1/2 text-gray-500"
          @click="showPassword = !showPassword"
        >
          {{ showPassword ? '🙈' : '👁️' }}
        </button>
      </div>

      <div class="relative">
        <label for="confirmPassword" class="block text-xs font-medium text-gray-700 sm:text-sm">
          Confirm Password
        </label>

        <input
          id="confirmPassword"
          v-model="confirmPassword"
          :type="showConfirmPassword ? 'text' : 'password'"
          autocomplete="new-password"
          placeholder="Confirm Password"
          class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-3 pr-10 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />

        <button
          type="button"
          aria-label="Toggle confirm password visibility"
          class="absolute right-3 top-[2.1rem] -translate-y-1/2 text-gray-500"
          @click="showConfirmPassword = !showConfirmPassword"
        >
          {{ showConfirmPassword ? '🙈' : '👁️' }}
        </button>
      </div>

      <p
        v-if="error"
        role="alert"
        class="rounded-lg border border-red-200 bg-red-50 p-3 text-xs text-red-600 sm:text-sm"
      >
        {{ error }}
      </p>

      <button
        type="submit"
        :disabled="auth.loading"
        class="w-full rounded-lg bg-indigo-600 py-3 text-sm font-semibold text-white hover:bg-indigo-700 disabled:opacity-50"
      >
        {{ auth.loading ? 'Creating...' : 'Create Account' }}
      </button>
    </form>

    <p class="mt-6 text-center text-xs text-gray-500 sm:text-sm">
      Already have an account?

      <RouterLink
        to="/login"
        class="font-semibold text-indigo-600 hover:underline"
      >
        Login
      </RouterLink>
    </p>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

import { useAuthStore } from '@/stores/auth'
import { getApiErrorMessage } from '@/utils/api-error'

const router = useRouter()
const auth = useAuthStore()

const error = ref('')

const showPassword = ref(false)
const showConfirmPassword = ref(false)

const confirmPassword = ref('')

const form = reactive({
  fullName: '',
  username: '',
  email: '',
  password: ''
})

async function handleRegister() {
  error.value = ''

  if (form.password !== confirmPassword.value) {
    error.value = 'Passwords do not match.'

    return
  }

  try {
    await auth.register(form)

    await router.push('/')
  } catch (err) {
    error.value = getApiErrorMessage(err, 'Unable to create your account. Please try again.')
  }
}
</script>
