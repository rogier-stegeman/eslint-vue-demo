<template>
  <div>
    <h1>{{ title }}</h1>
    <p>{{ message }}</p>
  </div>
</template>

<script setup lang="ts">
import type { Props } from './UsingTypeCorrectError.vue';
const props = defineProps<Props>();
</script>
