<template>
  <div class="fullscreen glass-header text-white text-center q-pa-md flex flex-center">
    <div>
      <div class="error-code">404</div>

      <div class="text-h2" style="opacity: 0.6">Ой. Тут порожньо...</div>

      <q-btn
        class="q-mt-xl shadow-5"
        color="white"
        text-color="primary"
        unelevated
        to="/"
        label="На головну"
        no-caps
        rounded
      />
    </div>
  </div>
</template>

<script>
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'ErrorNotFound'
})
</script>

<style lang="scss" scoped>
.error-code {
  font-size: 25vh;
  font-weight: bold;
  /* Додамо невелику тінь для об'єму на десктопі */
  text-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

.glass-header {
  /* Якщо клас не підтягнувся глобально, дублюємо градієнт */
  background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
}
</style>
