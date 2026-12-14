
<script>
export default {
  data() {
    return {
      cart: [],
      cartMessage: "",
      sortBy: "subject",
      sortOrder: "ascending",
      searchText: "",

      lessons: [
        { subject: "Mathematics", location: "Hendon", price: 100, spaces: 5 },
        { subject: "English Literature", location: "Colindale", price: 80, spaces: 5 },
        { subject: "Chess", location: "Brent Cross", price: 90, spaces: 5 },
        { subject: "Music", location: "Golders Green", price: 95, spaces: 5 },
        { subject: "Art", location: "Hendon", price: 70, spaces: 5 },
        { subject: "Coding", location: "Mill Hill", price: 120, spaces: 5 },
        { subject: "Web Design", location: "Finchley", price: 100, spaces: 5 },
        { subject: "Painting", location: "Brighton", price: 55, spaces: 5 },
        { subject: "English", location: "Edgware", price: 20, spaces: 5 },
        { subject: "Science", location: "London", price: 35, spaces: 5 }
      ]
    };
  },

  computed: {
    // Calculate total number of lessons
    totalLessons() {
      return this.lessons.length;
    },

    // Search and sort lessons
    sortedLessons() {
      const search = this.searchText.toLowerCase();

      return this.lessons
        .filter(lesson =>
          lesson.subject.toLowerCase().includes(search) ||
          lesson.location.toLowerCase().includes(search)
        )
        .sort((a, b) => {
          let result = 0;

          if (this.sortBy === "subject" || this.sortBy === "location") {
            result = a[this.sortBy].localeCompare(b[this.sortBy]);
          } else {
            result = a[this.sortBy] - b[this.sortBy];
          }

          return this.sortOrder === "descending" ? -result : result;
        });
    },

    // Calculate total items in basket
    cartCount() {
      return this.cart.reduce(
        (total, item) => total + item.quantity,
        0
      );
    },

    // Calculate total basket price
    cartTotal() {
      return this.cart.reduce(
        (total, item) => total + item.price * item.quantity,
        0
      );
    }
  },

  methods: {
    // Add lesson to basket
    addToCart(lesson) {
      this.cartMessage = "";

      // Check available spaces
      if (lesson.spaces <= 0) {
        this.cartMessage = "Sorry, no spaces available!";
        return;
      }

      const existingItem = this.cart.find(
        item =>
          item.subject === lesson.subject &&
          item.location === lesson.location
      );

      if (existingItem) {
        existingItem.quantity++;
      } else {
        this.cart.push({
          subject: lesson.subject,
          location: lesson.location,
          price: lesson.price,
          quantity: 1
        });
      }

      // Decrease available spaces
      lesson.spaces--;
    },

    // Remove lesson from basket
    removeFromCart(item) {
      const existingItem = this.cart.find(
        cartItem =>
          cartItem.subject === item.subject &&
          cartItem.location === item.location
      );

      if (existingItem) {
        // Find original lesson
        const lesson = this.lessons.find(
          lesson =>
            lesson.subject === item.subject &&
            lesson.location === item.location
        );

        // Restore available spaces
        if (lesson) {
          lesson.spaces++;
        }

        // Decrease basket quantity
        existingItem.quantity--;

        // Remove item when quantity reaches zero
        if (existingItem.quantity === 0) {
          this.cart = this.cart.filter(
            cartItem =>
              cartItem.subject !== item.subject ||
              cartItem.location !== item.location
          );
        }
      }

      this.cartMessage = "";
    }
  }
};
</script>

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
          placeholder="Try hen or art"
        />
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
        :key="lesson.subject + lesson.location"
      >
        <h2>{{ lesson.subject }}</h2>

        <p>Location: {{ lesson.location }}</p>
        <p>Price: £{{ lesson.price }}</p>
        <p>Spaces: {{ lesson.spaces }}</p>

        <button
          class="add-button"
          @click="addToCart(lesson)"
          :disabled="lesson.spaces <= 0"
        >
          {{ lesson.spaces <= 0 ? "Sold Out" : "Add to Cart" }}
        </button>
      </div>
    </div>

    <!-- Shopping Basket -->

    <div class="basket">
      <h2>Your Shopping Basket</h2>

      <!-- Error message -->
      <p v-if="cartMessage" class="error-message">
        {{ cartMessage }}
      </p>

      <div v-if="cart.length === 0">
        Your basket is empty.
      </div>

      <div v-else>
        <div
          v-for="item in cart"
          :key="item.subject + item.location"
          class="basket-item"
        >
          <p>{{ item.subject }} - {{ item.location }}</p>
          <p>Quantity: {{ item.quantity }}</p>
          <p>Price: £{{ item.price * item.quantity }}</p>

          <button
            class="remove-button"
            @click="removeFromCart(item)"
          >
            Remove
          </button>
        </div>

        <h3>Total Items: {{ cartCount }}</h3>
        <h3>Total Price: £{{ cartTotal }}</h3>
      </div>
    </div>
  </div>
</template>
