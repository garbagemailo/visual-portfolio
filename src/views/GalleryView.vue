<template>
  <div class="container">
    <div class="row">
      <div class="col-lg-4">
        <UploadForm @add="addWork" />
        <div class="card p-3">
          <h6>Управление хранилищем</h6>
          <button class="btn btn-outline-danger btn-sm mt-2" @click="clearAll">Очистить все (localStorage)</button>
        </div>
      </div>

      <div class="col-lg-8">
        <FiltersBar @filter="applyFilter" />
        <div v-if="filtered.length === 0" class="alert alert-secondary">Нет работ. Добавьте первую.</div>

        <div class="row g-3">
          <div v-for="work in paged" :key="work.id" class="col-sm-6 col-md-4">
            <ImageCard :work="work" @delete="deleteWork" @open="openModal" />
          </div>
        </div>

        <div class="mt-3 d-flex justify-content-between align-items-center">
          <small class="text-muted">Показано {{ paged.length }} из {{ filtered.length }}</small>
          <div>
            <button class="btn btn-sm btn-outline-secondary me-2" :disabled="page === 1" @click="page--">Назад</button>
            <button class="btn btn-sm btn-outline-secondary" :disabled="page >= totalPages" @click="page++">Вперед</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Modal -->
    <div v-if="modalOpen" class="modal-backdrop-custom" @click.self="closeModal">
      <div class="modal-content-custom bg-white p-3 rounded shadow">
        <div class="d-flex justify-content-between align-items-start mb-2">
          <h5 class="m-0">{{ modalWork.title }}</h5>
          <button class="btn btn-sm btn-outline-secondary" @click="closeModal">Закрыть</button>
        </div>
        <img :src="modalWork.image" :alt="modalWork.title" class="img-fluid mb-2" />
        <p>{{ modalWork.description }}</p>
        <p class="small text-muted">Теги: <span v-if="modalWork.tags.length">{{ modalWork.tags.join(', ') }}</span><span v-else>—</span></p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import UploadForm from '../components/UploadForm.vue'
import FiltersBar from '../components/FiltersBar.vue'
import ImageCard from '../components/ImageCard.vue'

const STORAGE_KEY = 'visual_portfolio_works'
const works = ref([])
const filtered = ref([])
const page = ref(1)
const perPage = 9
const modalOpen = ref(false)
const modalWork = ref({})

function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    works.value = raw ? JSON.parse(raw) : []
    applyFilter({ q: '', sort: 'newest', tag: '' })
  } catch (e) {
    console.error('Load error', e)
    works.value = []
  }
}

function save() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(works.value))
}

onMounted(load)
watch(works, save, { deep: true })

function addWork(work) {
  works.value.unshift(work)
  applyFilter(currentFilter.value)
}

function deleteWork(id) {
  if (!confirm('Удалить работу?')) return
  works.value = works.value.filter(w => w.id !== id)
  applyFilter(currentFilter.value)
}

function clearAll() {
  if (!confirm('Удалить все работы из localStorage?')) return
  works.value = []
  applyFilter(currentFilter.value)
}

const currentFilter = ref({ q: '', sort: 'newest', tag: '' })

function applyFilter({ q, sort, tag }) {
  currentFilter.value = { q, sort, tag }
  let list = [...works.value]
  if (q) list = list.filter(w => w.title.toLowerCase().includes(q.toLowerCase()))
  if (tag) list = list.filter(w => (w.tags || []).some(t => t.toLowerCase().includes(tag.toLowerCase())))
  if (sort === 'newest') list.sort((a,b) => new Date(b.createdAt) - new Date(a.createdAt))
  if (sort === 'oldest') list.sort((a,b) => new Date(a.createdAt) - new Date(b.createdAt))
  if (sort === 'title') list.sort((a,b) => a.title.localeCompare(b.title))
  filtered.value = list
  page.value = 1
}

const totalPages = computed(() => Math.max(1, Math.ceil(filtered.value.length / perPage)))
const paged = computed(() => {
  const start = (page.value - 1) * perPage
  return filtered.value.slice(start, start + perPage)
})

// modal
function openModal(work) {
  modalWork.value = work
  modalOpen.value = true
}
function closeModal() {
  modalOpen.value = false
  modalWork.value = {}
}
</script>
