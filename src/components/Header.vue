<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-light fixed-top shadow-sm">
    <div class="container">
      <router-link class="navbar-brand" to="/">VisualPortfolio</router-link>

      <button
        class="navbar-toggler"
        type="button"
        @click="open = !open"
      >
        <span class="navbar-toggler-icon">☰</span>
      </button>

      <div :class="['collapse navbar-collapse', open ? 'show' : '']">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <router-link class="nav-link" to="/">Главная</router-link>
          </li>
          <li class="nav-item">
            <router-link class="nav-link" to="/gallery">Галерея</router-link>
          </li>
          <li class="nav-item">
            <router-link class="nav-link" to="/profile">Профиль</router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
const open = ref(false)
</script>
