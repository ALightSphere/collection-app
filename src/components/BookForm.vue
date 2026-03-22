<template>
  <div>
    <div class="mb-3">
      <label class="form-label">Название</label>
      <input
        v-model="newBook"
        type="text"
        class="form-control"
        placeholder="Название"
        required
      />
    </div>
    <div class="mb-3">
      <label class="form-label">Описание</label>
      <textarea
        v-model="newDescription"
        class="form-control"
        placeholder="Описание"
        rows="2"
      ></textarea>
    </div>
    <div class="mb-4">
      <label class="form-label">Ссылка на фото</label>
      <input
        v-model="newPhoto"
        type="text"
        class="form-control"
        placeholder="https://..."
      />
    </div>
    <form @submit.prevent="submit" class="input-group mb-4">
      <button class="btn btn-primary w-100" type="submit">Добавить</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])

const newBook = ref('')
const newDescription = ref('')
const newPhoto = ref('')

const submit = () => {
  if (!newBook.value.trim()) return
  emit('add', {
    title: newBook.value,
    description: newDescription.value,
    photo: newPhoto.value
  })
  newBook.value = ''
  newDescription.value = ''
  newPhoto.value = ''
}
</script>

<style scoped>
.form-control {
  background-color: #1a1a1a;
  border: 1px solid #2e2e2e;
  color: #e8e8e8;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.85rem;
}

.form-control:focus {
  background-color: #1a1a1a;
  border-color: #22c55e;
  color: #e8e8e8;
  box-shadow: 0 0 0 0.2rem rgba(34, 197, 94, 0.2);
}

.form-control::placeholder {
  color: #555;
}

.form-label {
  font-size: 0.72rem;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 4px;
}

.btn-primary {
  background-color: #22c55e;
  border-color: #22c55e;
  color: #000;
  font-family: 'Unbounded', sans-serif;
  font-size: 0.7rem;
  font-weight: 700;
}

.btn-primary:hover {
  background-color: #16a34a;
  border-color: #16a34a;
  color: #000;
}
</style>
