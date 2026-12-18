<script setup lang="ts">
import type { Exercise } from "../core";

defineProps<{ exercise: Exercise | undefined }>();
</script>

<template>
  <img v-if="typeof exercise?.photo === 'string' && /^data:image\/(jpeg|png);base64,/.test(exercise.photo)" :src="exercise.photo" :alt="exercise.name" loading="lazy" />
</template>

<style scoped>
img {
  width: 100px;
  height: 80px;
  object-fit: contain;
  border-radius: 8px;
  background: white;
}
</style>
