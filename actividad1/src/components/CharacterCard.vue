<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  personaje: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="character-card">
    <img :src="personaje.imagen" :alt="personaje.nombre">
    <h3>{{ personaje.nombre }}</h3>
    <p>{{ personaje.descripcion }}</p>
  </div>
</template>

<style scoped>
.character-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  margin: 8px 0;
  background-color: #f9f9f9;
}

.character-card h3 {
  margin: 0 0 8px 0;
  color: #333;
  text-transform: capitalize;
}

.character-card p {
  margin: 0;
  color: #666;
  line-height: 1.4;
}
</style>
