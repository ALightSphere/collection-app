<template>
  <div class="row mb-4 align-items-center">
    <div class="col-auto">
      <span class="sort-label">Сортировка:</span>
    </div>
    <div class="col-md-3">
      <select :value="modelValue" @change="$emit('update:modelValue', $event.target.value)" class="form-select">
        <option value="newest">Сначала новые</option>
        <option value="oldest">Сначала старые</option>
        <option value="az">По алфавиту А–Я</option>
        <option value="za">По алфавиту Я–А</option>
      </select>
    </div>
  </div>
</template>

<script setup>
defineProps({
  modelValue: {
    type: String,
    required: true
  }
})

defineEmits(['update:modelValue'])
</script>

<style scoped>
.form-select {
  background-color: #1a1a1a;
  border: 1px solid #2e2e2e;
  color: #e8e8e8;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.85rem;
}

.form-select:focus {
  background-color: #1a1a1a;
  border-color: #22c55e;
  color: #e8e8e8;
  box-shadow: 0 0 0 0.2rem rgba(34, 197, 94, 0.2);
}

.form-select option {
  background-color: #1a1a1a;
  color: #e8e8e8;
}

.sort-label {
  font-size: 0.75rem;
  color: #555;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}
</style>
