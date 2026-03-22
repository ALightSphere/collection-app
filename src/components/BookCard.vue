<template>
  <div class="card h-100">
    <img
      v-if="book.photo"
      :src="book.photo"
      class="card-img-top"
      :alt="book.title"
    />
    <div class="card-body">
      <h5 class="card-title">{{ book.title }}</h5>
      <p class="card-text" v-if="book.description">{{ book.description }}</p>
      <button
        @click="$emit('remove', book.id)"
        class="btn btn-sm btn-danger mt-2"
      >
        Удалить
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
})

defineEmits(['remove'])
</script>

<style scoped>
.card {
  background-color: #1a1a1a;
  border: 1px solid #2e2e2e;
  transition: border-color 0.2s ease, transform 0.2s ease;
}

.card:hover {
  border-color: #22c55e;
  transform: translateY(-3px);
}

.card-title {
  font-family: 'Unbounded', sans-serif;
  font-size: 0.9rem;
  color: #22c55e;
}

.card-text {
  font-size: 0.8rem;
  color: #aaa;
  line-height: 1.6;
}

.card-img-top {
  height: 180px;
  object-fit: cover;
  border-bottom: 1px solid #2e2e2e;
}

.btn-sm.btn-danger {
  background-color: transparent;
  border: 1px solid #ef4444;
  color: #ef4444;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  transition: all 0.15s ease;
}

.btn-sm.btn-danger:hover {
  background-color: #ef4444;
  color: #fff;
}
</style>
