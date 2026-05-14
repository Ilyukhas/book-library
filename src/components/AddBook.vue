<template>
  <div class="add-book">
    <h3 class="section-title">
      <i class="fas fa-plus-circle"></i>
      Добавить новую книгу
    </h3>

    <form @submit.prevent="submitBook" class="book-form">
      <div class="form-group">
        <input
            v-model="title"
            type="text"
            placeholder="Название книги"
            required
            class="form-input"
        />
        <i class="fas fa-book form-icon"></i>
      </div>

      <div class="form-group">
        <input
            v-model="author"
            type="text"
            placeholder="Автор"
            required
            class="form-input"
        />
        <i class="fas fa-user form-icon"></i>
      </div>

      <div class="form-group">
        <input
            v-model="category"
            type="text"
            placeholder="Категория"
            required
            class="form-input"
        />
        <i class="fas fa-tag form-icon"></i>
      </div>

      <button type="submit" class="submit-button">
        <i class="fas fa-save"></i>
        Добавить книгу
      </button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: '',
      author: '',
      category: ''
    }
  },

  methods: {
    submitBook() {
      const newBook = {
        id: Date.now(),
        title: this.title,
        author: this.author,
        category: this.category
      }

      this.$emit('add-book', newBook)

      this.title = ''
      this.author = ''
      this.category = ''
    }
  }
}
</script>

<style scoped>
.add-book {
  margin-top: 1rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 15px;
}

.section-title {
  color: #333;
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.section-title i {
  color: #667eea;
  margin-right: 0.5rem;
}

.book-form {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.form-group {
  flex: 1;
  position: relative;
}

.form-input {
  width: 100%;
  padding: 0.8rem 1rem 0.8rem 2.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 0.9rem;
  transition: all 0.3s ease;
  font-family: 'Inter', sans-serif;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-icon {
  position: absolute;
  left: 0.8rem;
  top: 50%;
  transform: translateY(-50%);
  color: #999;
  font-size: 1rem;
}

.submit-button {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  font-family: 'Inter', sans-serif;
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

@media (max-width: 768px) {
  .book-form {
    flex-direction: column;
  }
}
</style>