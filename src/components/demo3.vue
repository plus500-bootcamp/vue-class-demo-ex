<template>
    <div>
        <h2>ref & reactive</h2>
        <p>Count: {{ count }}</p>
        <p>Name: {{ name }}</p>
        <p>Age: {{ age }}</p>
        <p>Is Student: {{ isStudent }}</p>
        <p>Fruits: {{ fruits[0] }}, {{ fruits[1] }}, {{ fruits[2] }}</p>
        <p>Person: {{ person.name }} {{ person.age }}</p>
    </div>
</template>

<script setup lang="ts">
    import { ref, computed, reactive  } from 'vue';
    import Vue from 'vue';

    interface Person {
        name: string;
        age: number;
    }

    const count = ref<number>(0);
    count.value++;
    const name = ref<string>('John');
    const age = ref<number>(20);
    const isStudent = ref<boolean>(true);
    const fruits = ref<string[]>(['apple', 'banana', 'cherry']);
    const person = reactive<Person>({ name: 'John', age: 20 });
    person.name = 'Jane';
</script>

<style scoped>
    .hello {
        max-width: 600px;
        margin: 0 auto;
    }
</style>