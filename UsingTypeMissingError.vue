<template>
  <div>
    <h1>{{ title }}</h1>
    <p>{{ message }}</p>
  </div>
</template>

<script setup lang="ts">
interface Props {
  title: string;
  message: string;
}
const props = defineProps < Props > ();
</script>
