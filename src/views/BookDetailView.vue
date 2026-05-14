<template>
  <div>
    <BookDetail :book="book" />
  </div>
</template>

<script>
import BookDetail from '../components/BookDetail.vue'

export default {
  components: {
    BookDetail
  },

  props: ['id'],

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
        }
      ]
    }
  },

  computed: {
    book() {
      return this.books.find(
        book => book.id == this.id
      )
    }
  }
}
</script>
