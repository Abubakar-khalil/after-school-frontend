
<script>
export default {
  data() {
    return {
      currentPage: "lessons",

      cart: [],
      cartMessage: "",
      checkoutMessage: "",

      sortBy: "subject",
      sortOrder: "ascending",
      searchText: "",

      customerName: "",
      customerPhone: "",

      confirmedOrder: null,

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
    totalLessons() {
      return this.lessons.length;
    },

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

    cartCount() {
      return this.cart.reduce(
        (total, item) => total + item.quantity,
        0
      );
    },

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
        const lesson = this.lessons.find(
          lesson =>
            lesson.subject === item.subject &&
            lesson.location === item.location
        );

        if (lesson) {
          lesson.spaces++;
        }

        existingItem.quantity--;

        if (existingItem.quantity === 0) {
          this.cart = this.cart.filter(
            cartItem =>
              cartItem.subject !== item.subject ||
              cartItem.location !== item.location
          );
        }
      }

      this.cartMessage = "";
    },

    // Open basket page
    openBasket() {
      this.cartMessage = "";
      this.currentPage = "cart";
    },

    // Go to checkout page
    proceedToCheckout() {
      if (this.cart.length === 0) {
        this.cartMessage = "Your basket is empty!";
        return;
      }

      this.checkoutMessage = "";
      this.currentPage = "checkout";
    },

    // Confirm booking
    placeOrder() {
      this.checkoutMessage = "";

      if (this.cart.length === 0) {
        this.checkoutMessage = "Your basket is empty!";
        return;
      }

      const namePattern = /^[A-Za-z][A-Za-z '-]{1,49}$/;

      if (!namePattern.test(this.customerName.trim())) {
        this.checkoutMessage = "Please enter a valid name!";
        return;
      }

      const phoneDigits = this.customerPhone.replace(/\D/g, "");

      if (phoneDigits.length < 10 || phoneDigits.length > 15) {
        this.checkoutMessage = "Please enter a valid phone number!";
        return;
      }

      // Save booking details before clearing the basket
      this.confirmedOrder = {
        customerName: this.customerName.trim(),
        customerPhone: this.customerPhone.trim(),
        items: this.cart.map(item => ({ ...item })),
        total: this.cartTotal
      };

      // Clear basket after successful booking
      this.cart = [];
      this.cartMessage = "";

      // Open confirmation page
      this.currentPage = "confirmation";
    },

    // Start a new booking
    startNewBooking() {
      this.customerName = "";
      this.customerPhone = "";
      this.checkoutMessage = "";
      this.confirmedOrder = null;
      this.currentPage = "lessons";
    }
  }
};
</script>

<template>
  <div class="container">

    <!-- Header -->
    <header class="top-bar">
      <h1>Lessons</h1>

      <button
        v-if="currentPage !== 'confirmation'"
        class="cart-button"
        @click="openBasket"
      >
        Cart ({{ cartCount }})
      </button>
    </header>

    <!-- PAGE 1: LESSONS -->
    <div v-if="currentPage === 'lessons'">

      <div class="controls">
        <div class="search-control">
          <label>Search</label>
          <input
            type="text"
            v-model="searchText"
            placeholder="Search lessons or locations"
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

      <p v-if="cartMessage" class="error-message">
        {{ cartMessage }}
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

    </div>

    <!-- PAGE 2: BASKET -->
    <div v-if="currentPage === 'cart'" class="basket">

      <h2>Your Shopping Basket</h2>

      <p v-if="cartMessage" class="error-message">
        {{ cartMessage }}
      </p>

      <div v-if="cart.length === 0">
        <p>Your basket is empty.</p>

        <button @click="currentPage = 'lessons'">
          Browse Lessons
        </button>
      </div>

      <div v-else>

        <div
          v-for="item in cart"
          :key="item.subject + item.location"
          class="basket-item"
        >
          <h3>{{ item.subject }}</h3>

          <p>Location: {{ item.location }}</p>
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

        <button @click="currentPage = 'lessons'">
          Continue Shopping
        </button>

        <button @click="proceedToCheckout">
          Proceed to Checkout
        </button>

      </div>
    </div>

    <!-- PAGE 3: CUSTOMER CHECKOUT -->
    <div v-if="currentPage === 'checkout'" class="checkout">

      <h2>Customer Checkout</h2>

      <p>Please enter your details to complete your booking.</p>

      <div>
        <label>Full Name</label>
        <input
          type="text"
          v-model="customerName"
          placeholder="Enter your full name"
        />
      </div>

      <div>
        <label>Phone Number</label>
        <input
          type="tel"
          v-model="customerPhone"
          placeholder="Enter your phone number"
        />
      </div>

      <h3>Booking Summary</h3>

      <div
        v-for="item in cart"
        :key="item.subject + item.location"
      >
        <p>
          {{ item.subject }} -
          {{ item.quantity }} x £{{ item.price }}
        </p>
      </div>

      <h3>Total Price: £{{ cartTotal }}</h3>

      <p v-if="checkoutMessage" class="error-message">
        {{ checkoutMessage }}
      </p>

      <button @click="currentPage = 'cart'">
        Back to Basket
      </button>

      <button @click="placeOrder">
        Confirm Booking
      </button>

    </div>

    <!-- PAGE 4: BOOKING CONFIRMATION -->
    <div
      v-if="currentPage === 'confirmation' && confirmedOrder"
      class="confirmation"
    >

      <h2>Booking Confirmed!</h2>

      <p>
        Thank you, {{ confirmedOrder.customerName }}!
      </p>

      <p>
        Your booking has been successfully placed.
      </p>

      <h3>Customer Details</h3>

      <p>Name: {{ confirmedOrder.customerName }}</p>
      <p>Phone: {{ confirmedOrder.customerPhone }}</p>

      <h3>Booked Lessons</h3>

      <div
        v-for="item in confirmedOrder.items"
        :key="item.subject + item.location"
      >
        <p>{{ item.subject }} - {{ item.location }}</p>
        <p>Quantity: {{ item.quantity }}</p>
        <p>Price: £{{ item.price * item.quantity }}</p>
      </div>

      <h3>Total Amount: £{{ confirmedOrder.total }}</h3>

      <p>We look forward to seeing you!</p>

      <button @click="startNewBooking">
        Return to Lessons
      </button>

    </div>

  </div>
</template>
