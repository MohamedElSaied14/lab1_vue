<template>

<div class="container">

  <h1>Book Store</h1>

  <h2>All Books</h2>

  <div class="grid">

    <div
      v-for="book in books"
      :key="book.id"
      class="card"
    >

      <h3>{{ book.title }}</h3>

      <p><b>Author:</b> {{ book.author }}</p>

      <p><b>Genre:</b> {{ book.genre }}</p>

      <p><b>Published:</b> {{ book.published }}</p>

      <p><b>Publisher:</b> {{ book.publisher }}</p>

      <p class="description">
        {{ book.description }}
      </p>

      <p class="isbn">
        <b>ISBN:</b> {{ book.isbn }}
      </p>

      <button
        @click="addToCart(book)"
        :disabled="isInCart(book.id)"
        :class="{ added: isInCart(book.id) }"
      >
        {{ isInCart(book.id) ? 'Added ✓' : 'Add to Cart' }}
      </button>

    </div>

  </div>

  <hr />

  <h2>Selected Books</h2>

  <div
    v-if="yourCards.length === 0"
    class="empty"
  >
    No books selected yet.
  </div>

  <div class="grid">

    <div
      v-for="(book, index) in yourCards"
      :key="book.id"
      class="card selected"
    >

      <h3>{{ book.title }}</h3>

      <p><b>Author:</b> {{ book.author }}</p>

      <p><b>Genre:</b> {{ book.genre }}</p>

      <p><b>Published:</b> {{ book.published }}</p>

      <p><b>Publisher:</b> {{ book.publisher }}</p>

      <p class="description">
        {{ book.description }}
      </p>

      <p class="isbn">
        <b>ISBN:</b> {{ book.isbn }}
      </p>

      <button
        class="remove-btn"
        @click="removeBook(index)"
      >
        Remove
      </button>

    </div>

  </div>

</div>

</template>

<script setup>

import { ref } from 'vue'

const books = ref([])
const yourCards = ref([])

const loadBooks = async () => {

  const res = await fetch(
    'https://fakerapi.it/api/v1/books?_quantity=10'
  )

  const data = await res.json()

  books.value = data.data
}

function isInCart(id) {

  return yourCards.value.some(
    b => b.id === id
  )
}

function addToCart(book) {

  if (!isInCart(book.id)) {

    yourCards.value.push(book)
  }
}

function removeBook(index) {

  yourCards.value.splice(index, 1)
}

loadBooks()

</script>