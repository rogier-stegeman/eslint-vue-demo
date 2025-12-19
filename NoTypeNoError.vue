<template>
  <div>
    <h1>{{ title }}</h1>
    <p>{{ message }}</p>
  </div>
</template>

<script setup>
// Correct: using defineProps with destructuring
const { title, message } = defineProps({
  title: String,
  message: String,
});
</script>
