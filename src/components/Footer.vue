<template>
  <footer class="bg-light text-center py-4 mt-5">
    <div class="container">
      <p class="mb-0">
        © {{ year }} Visual Portfolio — учебный проект.
        <span class="ms-2">Сделано для практики фронтенд-разработки.</span>
      </p>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'
const year = new Date().getFullYear()
</script>
