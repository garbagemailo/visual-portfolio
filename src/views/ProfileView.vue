<template>
  <div class="container">
    <h2 class="mb-3">Профиль — Мои работы</h2>
    <p class="text-muted">Здесь показываются работы с автором "You".</p>

    <div v-if="myWorks.length === 0" class="alert alert-secondary">У вас пока нет работ. Добавьте их в галерее.</div>

    <div class="row g-3">
      <div v-for="w in myWorks" :key="w.id" class="col-sm-6 col-md-4">
        <ImageCard :work="w" @delete="deleteWork" @open="openModal" />
      </div>
    </div>

    <div v-if="modalOpen" class="modal-backdrop-custom" @click.self="closeModal">
      <div class="modal-content-custom bg-white p-3 rounded shadow">
        <div class="d-flex justify-content-between align-items-start mb-2">
          <h5 class="m-0">{{ modalWork.title }}</h5>
          <button class="btn btn-sm btn-outline-secondary" @click="closeModal">Закрыть</button>
        </div>
        <img :src="modalWork.image" :alt="modalWork.title" class="img-fluid mb-2" />
        <p>{{ modalWork.description }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import ImageCard from '../components/ImageCard.vue'

const STORAGE_KEY = 'visual_portfolio_works'
const works = ref([])
const modalOpen = ref(false)
const modalWork = ref({})

function load() {
  const raw = localStorage.getItem(STORAGE_KEY)
  works.value = raw ? JSON.parse(raw) : []
}
onMounted(load)

const myWorks = computed(() => works.value.filter(w => w.author === 'You'))

function deleteWork(id) {
  if (!confirm('Удалить работу?')) return
  works.value = works.value.filter(w => w.id !== id)
  localStorage.setItem(STORAGE_KEY, JSON.stringify(works.value))
}

function openModal(work) {
  modalWork.value = work
  modalOpen.value = true
}
function closeModal() {
  modalOpen.value = false
  modalWork.value = {}
}
</script>
