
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
          subject: "Arts",
          location: "Edinburgh",
          price: 55,
          spaces: 20
        },
        {
          subject: "Biology",
          location: "Manchester",
          price: 35,
          spaces: 15
        },
        {
          subject: "Economics",
          location: "Birmingham",
          price: 15,
          spaces: 3
        },
        {
          subject: "Chemistry",
          location: "Bristol",
          price: 65,
          spaces: 15
        },
        {
          subject: "Physics",
          location: "East London",
          price: 35,
          spaces: 10
        },
        {
          subject: "Web Design",
          location: "Liverpool",
          price: 100,
          spaces: 8
        },
        {
          subject: "Painting",
          location: "Brighton",
          price: 10,
          spaces: 2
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