<template>
  <div class="book-card">
    <div class="book-icon">
      <i class="fas fa-book"></i>
    </div>
    <div class="book-info">
      <h3>{{ book.title }}</h3>
      <p class="author">
        <i class="fas fa-user"></i>
        {{ book.author }}
      </p>
      <p class="category">
        <i class="fas fa-tag"></i>
        {{ book.category }}
      </p>
    </div>
    <router-link :to="'/books/' + book.id" class="details-button">
      Подробнее
      <i class="fas fa-chevron-right"></i>
    </router-link>
  </div>
</template>

<script>
export default {
  props: {
    book: Object
  }
}
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.book-card:hover {
  transform: translateX(10px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.book-icon {
  font-size: 3rem;
  color: #667eea;
  background: linear-gradient(135deg, #667eea20, #764ba220);
  width: 70px;
  height: 70px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.book-info {
  flex: 1;
}

.book-info h3 {
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 1.2rem;
}

.author, .category {
  color: #666;
  margin: 0.3rem 0;
  font-size: 0.9rem;
}

.author i, .category i {
  margin-right: 0.5rem;
  color: #764ba2;
}

.details-button {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  padding: 0.6rem 1.2rem;
  border-radius: 10px;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.details-button:hover {
  transform: translateX(5px);
  gap: 0.8rem;
}

@media (max-width: 768px) {
  .book-card {
    flex-direction: column;
    text-align: center;
  }

  .details-button {
    width: 100%;
    justify-content: center;
  }
}
</style>