<template>
  <div>
    <h1>{{ props.title }}</h1>
    <p>{{ props.message }}</p>
  </div>
</template>

<script setup>
// Incorrect: not using destructuring with defineProps
const props = defineProps({
  title: String,
  message: String,
});
</script>
