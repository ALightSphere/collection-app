<template>
  <div class="container mt-5">

    <div class="d-flex align-items-center justify-content-center gap-3 mb-4">
      <h1 class="text-center mb-0">Моя коллекция</h1>
      <span class="badge-count">{{ books.length }}</span>
    </div>

    <div class="row">
      <div class="col-md-6 offset-md-3">
        <BookForm @add="addBook" />
      </div>
    </div>

    <hr class="separator mb-4" />

    <SortBar v-if="books.length > 0" v-model="sortOrder" />

    <div class="row" v-if="books.length > 0">
      <div
        v-for="book in sortedBooks"
        :key="book.id"
        class="col-md-4 mb-3"
      >
        <BookCard :book="book" @remove="removeBook" />
      </div>
    </div>

    <div class="text-center py-5 no-books" v-else>
      Коллекция пуста — добавьте первый элемент
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import BookForm from './components/BookForm.vue'
import BookCard from './components/BookCard.vue'
import SortBar from './components/SortBar.vue'

const books = ref([])
const sortOrder = ref('newest')

const addBook = (book) => {
  books.value.push({
    id: Date.now(),
    title: book.title,
    description: book.description,
    photo: book.photo
  })
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

const sortedBooks = computed(() => {
  const arr = [...books.value]
  if (sortOrder.value === 'newest') return arr.reverse()
  if (sortOrder.value === 'oldest') return arr
  if (sortOrder.value === 'az') return arr.sort((a, b) => a.title.localeCompare(b.title, 'ru'))
  if (sortOrder.value === 'za') return arr.sort((a, b) => b.title.localeCompare(a.title, 'ru'))
  return arr
})
</script>

<style>
body {
  background-color: #0f0f0f;
  color: #e8e8e8;
  font-family: 'JetBrains Mono', monospace;
}

h1 {
  font-family: 'Unbounded', sans-serif;
  font-size: 1.8rem;
  letter-spacing: -0.03em;
}

.badge-count {
  background-color: #22c55e;
  color: #000;
  font-family: 'Unbounded', sans-serif;
  font-size: 0.6rem;
  padding: 4px 8px;
  border-radius: 2px;
}

.separator {
  border-color: #2e2e2e;
}

.no-books {
  color: #444;
  font-size: 0.85rem;
}
</style>
