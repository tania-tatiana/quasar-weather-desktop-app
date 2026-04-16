<template>
  <q-page class="flex flex-center column">
    <div class="q-pa-md" style="max-width: 400px; width: 100%">
      <q-input v-model="city" label="Введіть місто" @keyup.enter="getWeather" outlined>
        <template v-slot:append>
          <q-btn round dense flat icon="search" @click="getWeather" />
        </template>
      </q-input>

      <q-card v-if="weather" class="q-mt-md bg-primary text-white text-center">
        <q-card-section>
          <div class="text-h6">{{ weather.name }}</div>
          <div class="text-h2">{{ Math.round(weather.main.temp) }}°C</div>
          <div class="text-subtitle1">{{ weather.weather[0].description }}</div>
          <img :src="`http://openweathermap.org/img/wn/${weather.weather[0].icon}@2x.png`" />
        </q-card-section>
      </q-card>
      <q-card v-if="error" class="q-mt-md bg-negative text-white text-center">
      <q-card-section class="row items-center no-wrap">
        <q-icon name="error_outline" size="md" class="q-mr-sm" />
        <div class="text-subtitle1">{{ error }}</div>
      </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import { api } from 'boot/axios'

const city = ref('')
const weather = ref(null)
const error = ref(null)
const apiKey = '2efc2b31c6fcce904697fb0486ef616a'

const getWeather = async () => {
  if (!city.value) return

  weather.value = null
  error.value = null

  try {
    const response = await api.get(
      `https://api.openweathermap.org/data/2.5/weather?q=${city.value}&units=metric&appid=${apiKey}&lang=uk`,
    )
    weather.value = response.data
  } catch (err) {
    error.value = `Місто "${city.value}" не знайдено. Перевірте назву.`
    console.error('Сталася помилка:', err)
  }
}
</script>
