<template>
  <div class="card h-100">
    <img :src="work.image" :alt="work.title" class="card-img-top card-img" loading="lazy" />
    <div class="card-body d-flex flex-column">
      <h5 class="card-title">{{ work.title }}</h5>
      <p class="card-text text-muted small mb-2">{{ truncatedDesc }}</p>

      <div class="mt-auto d-flex justify-content-between align-items-center">
        <div>
          <button class="btn btn-sm btn-outline-primary me-2" @click="$emit('open', work)">Просмотр</button>
          <button class="btn btn-sm btn-outline-danger" @click="$emit('delete', work.id)">Удалить</button>
        </div>
        <div>
          <small class="text-muted">{{ formattedDate }}</small>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
const props = defineProps({
  work: { type: Object, required: true }
})

const truncatedDesc = computed(() => {
  if (!props.work.description) return ''
  return props.work.description.length > 80
    ? props.work.description.slice(0, 77) + '...'
    : props.work.description
})

const formattedDate = computed(() => {
  const d = new Date(props.work.createdAt)
  return d.toLocaleString()
})
</script>
