<!-- Componente Hijo -->
<script setup>
import { defineProps } from 'vue'
import CharacterCard from './CharacterCard.vue'

const props = defineProps({
  personajes: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div class="character-list">
    <h2>Lista de Personajes</h2>
    <CharacterCard
      v-for="personaje in personajes"
      :key="personaje.id"
      :personaje="personaje"
    />
  </div>
</template>

<style scoped>
.character-list {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.character-list h2 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}
</style>
