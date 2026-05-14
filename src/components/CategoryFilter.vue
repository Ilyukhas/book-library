<template>
  <div class="category-filter">
    <label>
      <i class="fas fa-filter"></i>
      Фильтр по категории:
    </label>
    <select @change="selectCategory" class="filter-select">
      <option
          v-for="category in categories"
          :key="category"
          :value="category"
      >
        {{ category }}
      </option>
    </select>
  </div>
</template>

<script>
export default {
  props: {
    categories: Array
  },

  methods: {
    selectCategory(event) {
      this.$emit('filter-category', event.target.value)
    }
  }
}
</script>

<style scoped>
.category-filter {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.category-filter label {
  color: #333;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.category-filter label i {
  color: #667eea;
}

.filter-select {
  padding: 0.6rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 0.9rem;
  cursor: pointer;
  background: white;
  transition: all 0.3s ease;
  font-family: 'Inter', sans-serif;
}

.filter-select:hover {
  border-color: #667eea;
}

.filter-select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}
</style>