<template>
  <div class="user-counter">
    <div v-if="loading">Loading user data...</div>
    <div v-else>
      <h2>Welcome, {{ userName }}!</h2>
      <p>Count: {{ count }}</p>
      <p>Double Count: {{ doubleCount }}</p>
    </div>
  </div>
</template>

<script>
// UserCounter.vue - OPTIONS API (Legacy Code)
export default {
  data() {
    return {
      user: null,
      loading: false,
      count: 0,
      intervalId: null,
    };
  },
  computed: {
    doubleCount() {
      return this.count * 2;
    },
    userName() {
      return this.user?.name || "Guest";
    },
  },
  methods: {
    async fetchUser() {
      this.loading = true;
      const res = await fetch("https://jsonplaceholder.typicode.com/users/1");
      this.user = await res.json();
      this.loading = false;
    },
    increment() {
      this.count++;
    },
    startCounter() {
      this.intervalId = setInterval(() => this.increment(), 1000);
    },
  },
  mounted() {
    this.fetchUser();
    this.startCounter();
  },
  beforeUnmount() {
    if (this.intervalId) clearInterval(this.intervalId);
  },
};
</script>

<style scoped>
.user-counter {
  padding: 2rem;
  text-align: center;
}
</style>
