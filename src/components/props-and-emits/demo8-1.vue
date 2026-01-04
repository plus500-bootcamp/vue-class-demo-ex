<script setup lang="ts">
// Simple props with primitives
// const props = defineProps<{
//   title: string;
//   count: number;
//   isActive?: boolean; // Optional prop
// }>();

// Using an interface for complex props
interface User {
  id: number;
  name: string;
  email: string;
  role: "admin" | "user";
}

interface Props {
  user: User;
  showDetails?: boolean;
  onUpdate?: (user: User) => void;
}

const props = defineProps<Props>();
</script>

<template>
  <div>
    <h2>User Profile</h2>
    <p>Name: {{ user.name }}</p>
    <p>Email: {{ user.email }}</p>
    <p>Role: {{ user.role }}</p>
    <div v-if="showDetails">
      <p>User ID: {{ user.id }}</p>
    </div>
    <button @click="props.onUpdate(props.user)">Update User</button>
  </div>
</template>
