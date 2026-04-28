<template>
  <div class="login-page">
    <h1>Login</h1>

    <form @submit.prevent="handleLogin">
      <input v-model="form.email" type="email" placeholder="Email" />
      <input v-model="form.password" type="password" placeholder="Password" />

      <button type="submit" :disabled="loading">
        {{ loading ? 'Loading...' : 'Login' }}
      </button>
    </form>

    <p v-if="error">{{ error }}</p>
  </div>
</template>

<script setup lang="ts">
interface LoginResponse {
  token: string
}

const router = useRouter()

const form = reactive({
  email: '',
  password: ''
})

const loading = ref<boolean>(false)
const error = ref<string>('')

const handleLogin = async (): Promise<void> => {
  error.value = ''
  loading.value = true

  try {
    const response = await $fetch<LoginResponse>('https://127.0.0.1:8000/api/auth/login', {
      method: 'POST',
      body: {
        email: form.email,
        password: form.password
      }
    })

    localStorage.setItem('access_token', response.token)

    await router.push('/dashboard')
  } catch {
    error.value = 'Invalid email or password.'
  } finally {
    loading.value = false
  }
}
</script>