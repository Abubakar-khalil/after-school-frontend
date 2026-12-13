
<script>
export default {
  data() {
    return {
      cartCount: 0,

      lessons: [
        {
          subject: "Mathematics",
          location: "London",
          price: 25,
          spaces: 5
        },
        {
          subject: "English",
          location: "London",
          price: 20,
          spaces: 3
        },
        {
          subject: "Science",
          location: "London",
          price: 35,
          spaces: 7
        }
      ]
    }
  },

  methods: {
    addToCart() {
      this.cartCount++
    }
  }
}
</script>

<template>
  <div class="container">

    <h1>After-School Classes</h1>

    <p>Find and book your favourite classes!</p>

    <h2>Available Lessons</h2>

    <p>Basket: {{ cartCount }}</p>

    <div
      class="lesson"
      v-for="lesson in lessons"
      :key="lesson.subject"
    >
      <h3>{{ lesson.subject }}</h3>

      <p>Location: {{ lesson.location }}</p>

      <p>Price: £{{ lesson.price }}</p>

      <p>Available spaces: {{ lesson.spaces }}</p>

      <button @click="addToCart">
        Add to Cart
      </button>

    </div>

  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #2563eb;
}

.lesson {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 20px;
  margin-top: 20px;
}

button {
  background-color: #2563eb;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
