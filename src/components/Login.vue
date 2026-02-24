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

    <v-form validate-on="submit lazy" @submit.prevent="login">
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

      <v-alert
        v-if="errorMessage"
        type="error"
        class="mt-4"
      >
        {{ errorMessage }}
      </v-alert>
      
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
import axios from '../config/axios'
import { useRouter } from 'vue-router'

const router = useRouter()

const userName = ref('')
const password = ref('')
const errorMessage = ref('')
const loading = ref(false)
const showPassword = ref(false)

const rules = [
  value => !!value || 'Campo requerido'
]

const login = async() => {
  errorMessage.value = ''
  loading.value = true
  
  try {
    if (!userName.value || !password.value) {
      errorMessage.value = "Completar los datos correctamente"
      return
    }
    
    const response = await axios.post('/login', {
      email: userName.value,
      password: password.value
    })

    console.log('Respuesta completa:', response.data)
    console.log('Valor de acceso:', response.data.acceso)
    console.log('Tipo de acceso:', typeof response.data.acceso)
    
    if (response.data.acceso && response.data.token) {
      localStorage.setItem('token', response.data.token)
      await router.push('/home')
    } else {
      errorMessage.value = 'Usuario o contraseña incorrectos'
    }
      
  } catch(error) {
    console.error('Error en login:', error)
    errorMessage.value = "Ocurrió un error al conectarse con el servidor"
  } finally {
    loading.value = false
  }
}
</script>