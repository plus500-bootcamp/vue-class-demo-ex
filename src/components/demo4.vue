<!-- v-bind  and v-on-->

<template>
  <div>
    <h2>v-bind & v-on</h2>
    <img :src="imageUrl" alt="Vue Logo" />
    <div :class="{ highlight: isActive, inactive: !isActive }">
      This div's style changes with 'isActive'. Current value: {{ isActive }}.
    </div>
    <button @click="toggleActive">Toggle Active</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const isActive = ref<boolean>(false);
const imageUrl = ref<string>("https://vuejs.org/images/logo.png");
const toggleActive = (): void => {
  isActive.value = !isActive.value;
};
</script>

<style scoped>
.highlight {
  background-color: #42b983;
  color: white;
}
.inactive {
  background-color: #f5f5f5;
  color: #333;
}
img {
  width: 100px;
  height: 100px;
}
</style>
