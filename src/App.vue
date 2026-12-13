<script>
export default {
  data() {
    return {
      cartCount: 0,
      sortBy: "subject",
      sortOrder: "ascending",
      searchText: "",

      lessons: [
        {
          subject: "Mathematics",
          location: "Hendon",
          price: 100,
          spaces: 5,
        },
        {
          subject: "English Literature",
          location: "Colindale",
          price: 80,
          spaces: 5,
        },
        {
          subject: "Science",
          location: "Brent Cross",
          price: 90,
          spaces: 5,
        },
        {
          subject: "Music",
          location: "Golders Green",
          price: 95,
          spaces: 5,
        },
        {
          subject: "Art",
          location: "Hendon",
          price: 70,
          spaces: 5,
        },
        {
          subject: "Coding",
          location: "Mill Hill",
          price: 120,
          spaces: 5,
        },
        {
          subject: "Web Design",
          location: "Finchley",
          price: 100,
          spaces: 5,
        },
        {
          subject: "Painting",
          location: "Brighton",
          price: 55,
          spaces: 5,
        },
        {
          subject: "English",
          location: "Edgware",
          price: 20,
          spaces: 5,
        },
        {
          subject: "Science",
          location: "London",
          price: 35,
          spaces: 5,
        },
      ],
    };
  },

  computed: {
    totalLessons() {
      return this.lessons.length;
    },

    
sortedLessons() {
  const search = this.searchText.toLowerCase()

  return this.lessons
    .filter(lesson =>
      lesson.subject.toLowerCase().includes(search) ||
      lesson.location.toLowerCase().includes(search)
    )
    .sort((a, b) => {

      let result = 0

      if (this.sortBy === "subject" || this.sortBy === "location") {
        result = a[this.sortBy].localeCompare(b[this.sortBy])
      } else {
        result = a[this.sortBy] - b[this.sortBy]
      }

      return this.sortOrder === "descending" ? -result : result
    })
}
  },

  methods: {
    addToCart() {
      this.cartCount++;
    },
  },
};
</script>

<
<template>
  <div class="container">

    <header class="top-bar">
      <h1>Lessons</h1>

      <button class="cart-button">
        Cart ({{ cartCount }})
      </button>
    </header>

    <div class="controls">

      <div class="search-control">
        <label>Search</label>
        <input
          type="text"
          v-model="searchText"
          placeholder="Try hen, 90 or art"
        >
      </div>

      <div class="sort-control">
        <label>Sort by</label>
        <select v-model="sortBy">
          <option value="subject">Subject</option>
          <option value="location">Location</option>
          <option value="price">Price</option>
          <option value="spaces">Spaces</option>
        </select>
      </div>

      <button
        :class="{ active: sortOrder === 'ascending' }"
        @click="sortOrder = 'ascending'"
      >
        Ascending
      </button>

      <button
        :class="{ active: sortOrder === 'descending' }"
        @click="sortOrder = 'descending'"
      >
        Descending
      </button>

    </div>

    <p class="lesson-count">
      Showing {{ sortedLessons.length }} of {{ totalLessons }} lessons
    </p>

    <div class="lesson-grid">

      <div
        class="lesson-card"
        v-for="lesson in sortedLessons"
        :key="lesson.subject"
      >

        <h2>{{ lesson.subject }}</h2>

        <p>Location: {{ lesson.location }}</p>

        <p>Price: £{{ lesson.price }}</p>

        <p>Spaces: {{ lesson.spaces }}</p>

        <button
          class="add-button"
          @click="addToCart"
        >
          Add to Cart
        </button>

      </div>

    </div>

  </div>
</template>
