<template>
  <div id="app">
    <img src="./assets/logo.png" alt="Vue logo" v-if="false" />
    <h1>Welcome to Vue 2.7 DEMO env</h1>
    <!-- <demo1 /> -->

    <!-- <HelloWorld /> -->
    <!-- <demo2 /> -->

    <!-- <demo3 /> -->
    <!-- <demo4 /> -->
    <!-- <demo5 /> -->
    <!-- <demo6 /> -->

    <!-- <counter /> -->
    <!-- <counter_solution /> -->

    <!-- <legacy /> -->
    <!-- <legacy_solution /> -->

    <!-- <demo7 /> -->
    <!-- <demo8_1
      :user="{
        id: 1,
        name: 'John Doe',
        email: 'john@example.com',
        role: 'admin',
      }"
      :showDetails="true"
      :onUpdate="handleUserUpdate"
    /> -->
    <!-- <demo8_2
      @update="handleUpdate"
      @delete="handleDelete"
      @change="handleChange"
      @submit="handleSubmit"
    /> -->

    <!-- <parent /> -->
    <!-- <parent_solution /> -->
  </div>
</template>

<script setup lang="ts">
import HelloWorld from "./components/HelloWorld.vue";
import demo1 from "./components/demo1.vue";
import demo2 from "./components/demo2.vue";
import demo3 from "./components/demo3.vue";
import demo4 from "./components/demo4.vue";
import demo5 from "./components/demo5.vue";
import demo6 from "./components/demo6.vue";
import demo7 from "./components/demo7.vue";
import demo8_1 from "./components/props-and-emits/demo8-1.vue";
import demo8_2 from "./components/props-and-emits/demo8-2.vue";
import counter from "./components/ex/counter.vue";
import counter_solution from "./components/ex/ex1/counter-solution.vue";
import parent_solution from "./components/ex/ex2/solution/parent.vue";
import parent from "./components/ex/ex2/parent.vue";
import legacy from "./components/ex/ex3/legacy.vue";
import legacy_solution from "./components/ex/ex3/legacy-solution.vue";
// ------------------------------------------------------------
// For Demo 8-1
// interface User {
//   id: number;
//   name: string;
//   email: string;
//   role: "admin" | "user";
// }
// const handleUserUpdate = (user: User) => {
//   console.log("User updated:", user);
// };
// ------------------------------------------------------------
// For Demo 8-2 - Emits demonstration
// interface User {
//   id: number;
//   name: string;
// }

// const handleUpdate = (id: number) => {
//   console.log("Update event received! User ID:", id);
//   alert(`Update event received! User ID: ${id}`);
// };

// const handleDelete = (id: number) => {
//   console.log("Delete event received! User ID:", id);
//   alert(`Delete event received! User ID: ${id}`);
// };

// const handleChange = (user: User) => {
//   console.log("Change event received! User:", user);
//   alert(`Change event received! User: ${user.name} (ID: ${user.id})`);
// };

// const handleSubmit = () => {
//   console.log("Submit event received! (no payload)");
//   alert("Submit event received! (no payload)");
// };
// ------------------------------------------------------------
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

h1 {
  color: #42b983;
}
</style>
