<template>
  <form @submit.prevent="onSubmit" class="card p-3 mb-4">
    <h5 class="mb-3">Добавить иллюстрацию</h5>

    <div class="mb-3">
      <label class="form-label">Название</label>
      <input v-model="title" required class="form-control" placeholder="Название работы" />
    </div>

    <div class="mb-3">
      <label class="form-label">Описание</label>
      <textarea v-model="description" class="form-control" placeholder="Краткое описание"></textarea>
    </div>

    <div class="mb-3">
      <label class="form-label">Теги (через запятую)</label>
      <input v-model="tagsInput" class="form-control" placeholder="например: fantasy, character" />
    </div>

    <div class="mb-3">
      <label class="form-label">Файл изображения</label>
      <input ref="fileInput" @change="onFile" type="file" accept="image/*" class="form-control" required/>
    </div>

    <div class="d-flex gap-2">
      <button class="btn btn-primary" type="submit">Добавить</button>
      <button class="btn btn-outline-secondary" type="button" @click="resetForm">Очистить</button>
    </div>
  </form>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['add'])
const title = ref('')
const description = ref('')
const tagsInput = ref('')
const file = ref(null)
const fileInput = ref(null)

function onFile(e) {
  const f = e.target.files[0]
  if (f) file.value = f
}

function resetForm() {
  title.value = ''
  description.value = ''
  tagsInput.value = ''
  file.value = null
  if (fileInput.value) fileInput.value.value = ''
}

function onSubmit() {
  if (!file.value) return alert('Выберите файл')
  const reader = new FileReader()
  reader.onload = () => {
    const base64 = reader.result
    const work = {
      id: Date.now().toString(),
      title: title.value,
      description: description.value,
      tags: tagsInput.value.split(',').map(t => t.trim()).filter(Boolean),
      image: base64,
      createdAt: new Date().toISOString(),
      author: 'You'
    }
    emit('add', work)
    resetForm()
  }
  reader.readAsDataURL(file.value)
}
</script>
