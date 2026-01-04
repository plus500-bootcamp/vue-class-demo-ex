<!-- Emits -->
<script setup lang="ts">
import { ref } from "vue";

interface User {
  id: number;
  name: string;
}

// Define emit signatures with payload types
const emit = defineEmits<{
  (e: "update", id: number): void;
  (e: "delete", id: number): void;
  (e: "change", user: User): void;
  (e: "submit"): void; // No payload
}>();

const user = ref<User>({ id: 1, name: "Jane" });

function handleUpdate(): void {
  // TypeScript enforces correct payload type
  emit("update", user.value.id);

  // This would error - wrong type
  // emit('update', 'wrong');
}

function handleDelete(): void {
  emit("delete", user.value.id);
}

function handleChange(): void {
  emit("change", user.value);
}

function handleSubmit(): void {
  emit("submit");
}
</script>
<template>
  <div class="demo-container">
    <h2>Emits Demonstration (Demo 8-2)</h2>
    <div class="user-info">
      <p><strong>User ID:</strong> {{ user.id }}</p>
      <p><strong>User Name:</strong> {{ user.name }}</p>
    </div>
    <div class="button-group">
      <button @click="handleUpdate" class="btn-update">
        Emit Update (with ID)
      </button>
      <button @click="handleDelete" class="btn-delete">
        Emit Delete (with ID)
      </button>
      <button @click="handleChange" class="btn-change">
        Emit Change (with User object)
      </button>
      <button @click="handleSubmit" class="btn-submit">
        Emit Submit (no payload)
      </button>
    </div>
    <div class="info-box">
      <p>Click any button to emit an event to the parent component (App.vue)</p>
    </div>
  </div>
</template>
<style scoped>
.demo-container {
  max-width: 600px;
  margin: 20px auto;
  padding: 20px;
  border: 2px solid #42b983;
  border-radius: 8px;
  background-color: #f9f9f9;
}

h2 {
  color: #42b983;
  margin-top: 0;
}

.user-info {
  background-color: white;
  padding: 15px;
  border-radius: 5px;
  margin-bottom: 20px;
  text-align: left;
}

.user-info p {
  margin: 5px 0;
}

.button-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

button {
  padding: 12px 20px;
  font-size: 16px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s ease;
  color: white;
  font-weight: bold;
}

.btn-update {
  background-color: #3498db;
}

.btn-update:hover {
  background-color: #2980b9;
}

.btn-delete {
  background-color: #e74c3c;
}

.btn-delete:hover {
  background-color: #c0392b;
}

.btn-change {
  background-color: #f39c12;
}

.btn-change:hover {
  background-color: #e67e22;
}

.btn-submit {
  background-color: #2ecc71;
}

.btn-submit:hover {
  background-color: #27ae60;
}

.info-box {
  background-color: #fff3cd;
  padding: 10px;
  border-radius: 5px;
  border-left: 4px solid #ffc107;
}

.info-box p {
  margin: 0;
  color: #856404;
  font-size: 14px;
}
</style>
