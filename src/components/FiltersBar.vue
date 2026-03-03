<template>
  <div class="d-flex gap-2 align-items-center mb-3">
    <input v-model="q" @input="emitFilter" class="form-control" placeholder="Поиск по названию..."/>
    <select v-model="sort" @change="emitFilter" class="form-select" style="width: 200px;">
      <option value="newest">Сначала новые</option>
      <option value="oldest">Сначала старые</option>
      <option value="title">По названию</option>
    </select>
    <input v-model="tag" @input="emitFilter" class="form-control" placeholder="Фильтр по тэгу" style="width: 180px;" />
    <button class="btn btn-outline-secondary" @click="clear">Сброс</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['filter'])
const q = ref('')
const sort = ref('newest')
const tag = ref('')

function emitFilter() {
  emit('filter', { q: q.value, sort: sort.value, tag: tag.value })
}
function clear() {
  q.value = ''
  sort.value = 'newest'
  tag.value = ''
  emitFilter()
}
</script>
