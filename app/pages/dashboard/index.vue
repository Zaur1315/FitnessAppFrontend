<template>
  <div>
    <h1>Dashboard</h1>

    <p v-if="loading">Loading...</p>
    <p v-else-if="error">{{ error }}</p>

    <div v-else>
      <p>User ID: {{ user?.id }}</p>
      <p>Email: {{ user?.email }}</p>
      <p>Roles: {{ user?.roles?.join(', ') }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
interface User {
  id: number
  email: string
  roles: string[]
}

interface MeResponse {
  user: User
}

const user = ref<User | null>(null)
const loading = ref<boolean>(true)
const error = ref<string>('')

onMounted(async (): Promise<void> => {
  const token = localStorage.getItem('access_token')

  if (!token) {
    await navigateTo('/auth/login')
    return
  }

  try {
    const response = await $fetch<MeResponse>('https://127.0.0.1:8000/api/me', {
      headers: {
        Authorization: `Bearer ${token}`
      }
    })

    user.value = response.user
  } catch {
    localStorage.removeItem('access_token')
    error.value = 'Session expired. Please login again.'
    await navigateTo('/auth/login')
  } finally {
    loading.value = false
  }
})
</script>