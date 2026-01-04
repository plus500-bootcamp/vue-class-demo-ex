<template>
  <div>
    <p>Items: {{ itemCount }}</p>
    <button @click="logItemCount">Log Item Count</button>
    <button @click="addZeroQuantityItem">Add Zero-Quantity Item</button>
    <ul>
      <li v-for="item in cart" :key="item.name">
        {{ item.name }} - {{ item.price }} - {{ item.quantity }}
      </li>
    </ul>
    <p>Total: {{ formattedTotal }}</p>
    <div>
      <h3>Add Item</h3>
      <input type="text" v-model="newItem.name" />
      <input type="number" v-model="newItem.price" />
      <input type="number" v-model="newItem.quantity" />
      <button @click="addItem">Add Item</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";

interface Product {
  name: string;
  price: number;
  quantity: number;
}

const newItem = ref<Product>({ name: "", price: 0, quantity: 0 });
const addItem = () => {
  cart.value.push(newItem.value);
  newItem.value = { name: "", price: 0, quantity: 0 };
};

const cart = ref<Product[]>([
  { name: "Laptop", price: 999, quantity: 1 },
  { name: "Mouse", price: 29, quantity: 2 },
]);

// Computed with automatic type inference
const totalPrice = computed(() => {
  return cart.value.reduce((sum, item) => {
    return sum + item.price * item.quantity;
  }, 0);
});

// Computed with explicit return type
const itemCount = computed<number>(() => {
  console.log("itemCount computed!");
  return cart.value.reduce((count, item) => count + item.quantity, 0);
});

// Computed returning formatted string
const formattedTotal = computed(() => {
  console.log("Fommating itemCount…");
  return `$${totalPrice.value.toFixed(2)}`;
});
const logItemCount = () => {
  console.log("itemCount when button clicked:", itemCount.value);
};
const addZeroQuantityItem = () => {
  cart.value.push({ name: "Empty", price: 0, quantity: 0 });
};
</script>

<style scoped>
li {
  list-style: none;
  margin: 10px 0;
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
  background-color: #f5f5f5;
}
</style>
