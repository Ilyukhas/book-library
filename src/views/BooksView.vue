<template>
  <div class="books-view">
    <h2 class="page-title">
      <i class="fas fa-book"></i>
      Каталог книг
    </h2>

    <div class="controls">
      <CategoryFilter
          :categories="categories"
          @filter-category="filterBooks"
      />

      <AddBook @add-book="addBook" />
    </div>

    <BookList :books="filteredBooks" />
  </div>
</template>

<script>
import BookList from '../components/BookList.vue'
import AddBook from '../components/AddBook.vue'
import CategoryFilter from '../components/CategoryFilter.vue'

export default {
  components: {
    BookList,
    AddBook,
    CategoryFilter
  },

  data() {
    return {
      books: [
        {
          id: 1,
          title: 'Война и мир',
          author: 'Лев Толстой',
          category: 'Классика'
        },
        {
          id: 2,
          title: '1984',
          author: 'Джордж Оруэлл',
          category: 'Антиутопия'
        },
        {
          id: 3,
          title: 'Мастер и Маргарита',
          author: 'Михаил Булгаков',
          category: 'Классика'
        },
        {
          id: 4,
          title: 'Гарри Поттер и философский камень',
          author: 'Дж.К. Роулинг',
          category: 'Фэнтези'
        }
      ],

      filteredBooks: [],

      categories: ['Все', 'Классика', 'Антиутопия', 'Фэнтези']
    }
  },

  created() {
    this.filteredBooks = this.books
  },

  methods: {
    addBook(book) {
      this.books.push(book)
      this.filterBooks('Все')
    },

    filterBooks(category) {
      if (category === 'Все') {
        this.filteredBooks = this.books
      } else {
        this.filteredBooks = this.books.filter(
            book => book.category === category
        )
      }
    }
  }
}
</script>

<style scoped>
.books-view {
  animation: slideUp 0.5s ease;
}

.page-title {
  font-size: 2rem;
  color: white;
  margin-bottom: 2rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.page-title i {
  margin-right: 1rem;
}

.controls {
  background: white;
  padding: 1.5rem;
  border-radius: 15px;
  margin-bottom: 2rem;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>