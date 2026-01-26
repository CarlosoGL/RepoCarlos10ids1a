<template>
  <v-sheet
    class="mx-auto pa-6"
    max-width="360"
    elevation="4"
    rounded
  >
    <div class="text-h6 text-center mb-4">
      Iniciar sesión
    </div>

    <v-form validate-on="submit lazy" @submit.prevent="submit">
      <!-- USER -->
      <v-text-field
        v-model="userName"
        :rules="rules"
        label="User name"
        prepend-inner-icon="mdi-account"
        variant="outlined"
        density="comfortable"
      />

      <!-- PASSWORD -->
      <v-text-field
        v-model="password"
        :type="showPassword ? 'text' : 'password'"
        label="Password"
        prepend-inner-icon="mdi-lock"
        :append-inner-icon="showPassword ? 'mdi-eye-off' : 'mdi-eye'"
        @click:append-inner="showPassword = !showPassword"
        variant="outlined"
        density="comfortable"
        class="mt-2"
      />

      <v-btn
        :loading="loading"
        class="mt-4"
        color="primary"
        type="submit"
        block
      >
        Login
      </v-btn>
    </v-form>
  </v-sheet>
</template>
<script setup>
import { ref } from 'vue'

const userName = ref('')
const password = ref('')
const showPassword = ref(false)
const loading = ref(false)

const rules = [
  value => !!value || 'Campo requerido'
]

async function submit () {
  loading.value = true
  setTimeout(() => {
    loading.value = false
  }, 1000)
}
</script>
