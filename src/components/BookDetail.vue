<template>
  <div v-if="book">
    <h2>{{ book.title }}</h2>

    <p><strong>Автор:</strong> {{ book.author }}</p>

    <p><strong>Категория:</strong> {{ book.category }}</p>
  </div>

  <div v-else>
    <p>Книга не найдена.</p>
  </div>
</template>

<script>
export default {
  props: {
    book: Object
  }
}
</script>
