<!-- Template Directives -->

<template>
  <div>
    <h2>Template Directives</h2>
    <h3>v-if & v-else</h3>
    <p v-if="isActive">This is a paragraph is active</p>
    <p v-else>This is a paragraph is not active</p>
    <button @click="isActive = !isActive">Toggle Active</button>
    <h3>v-show</h3>
    <p v-show="toShow">This is a paragraph to show if true</p>
    <p v-show="!toShow">This is a paragraph to show if false</p>
    <button @click="toShow = !toShow">Toggle Show</button>
    <h3>v-for</h3>
    <p v-for="(item, index) in items" :key="index">{{ item }}</p>
    <h3>v-model</h3>
    <input type="text" v-model="name" />
    <h3>Name: {{ name }}</h3>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
const isActive = ref<boolean>(true);
const toShow = ref<boolean>(false);
const items = ref<string[]>(["item1", "item2", "item3"]);
const name = ref<string>("John");
</script>

<style scoped>
h3 {
  color: #42b983;
}

button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}

p {
  color: #333;
  font-size: 1.2rem;
  font-weight: bold;
  margin: 10px 0;
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
  background-color: #f5f5f5;
  text-align: center;
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
}
</style>
