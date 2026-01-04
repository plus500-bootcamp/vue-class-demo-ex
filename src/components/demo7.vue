<!-- watch and watchEffect -->
<script setup lang="ts">
import { ref, watch, watchEffect } from "vue";

interface Character {
  name: string;
  age: number;
  gender: string;
  status: string;
  species: string;
  image: string;
}

const count = ref<number>(0);
const doubled = ref<number>(0);
const data = ref<Character | null>(null);

// Watch specific source
watch(count, (newVal, oldVal) => {
  console.log(`--- Single watch: ${oldVal} → ${newVal} ---`);
  doubled.value = newVal * 2;
});

// Watch multiple sources
watch([count, doubled], ([newCount, newDoubled], [oldCount, oldDoubled]) => {
  console.log("--- Multiple watch: Either changed ---");
  console.log(`Count: ${oldCount} → ${newCount}`);
  console.log(`Doubled: ${oldDoubled} → ${newDoubled}`);
});

watchEffect(async () => {
  const getRandomNumber = () => {
    return Math.floor(Math.random() * 100);
  };
  const randomNumber = getRandomNumber();
  const url = `https://futuramaapi.com/api/characters/${randomNumber}`;
  const response = await fetch(url);
  const fetchedData = await response.json();
  data.value = fetchedData;
});
</script>

<template>
  <div>
    <h3>watch and watchEffect</h3>
    <p>Count: {{ count }}</p>
    <p>Doubled: {{ doubled }}</p>
    <button @click="count++">Increment Count</button>

    <div v-if="data">
      <h4>{{ data.name }}</h4>
      <p>Age: {{ data.age }}</p>
      <p>Gender: {{ data.gender }}</p>
      <p>Status: {{ data.status }}</p>
      <p>Species: {{ data.species }}</p>
      <img :src="data.image" alt="Character Image" />
    </div>
  </div>
</template>

<style scoped>
img {
  width: 100px;
  height: 100px;
}
</style>
