<script setup>
import CharacterList from './components/CharacterList.vue'

const personajes = [
  {
    id: '1',
    nombre: 'pikachu',
    descripcion: 'Pikachu es un Pokémon de tipo eléctrico introducido en la primera generación. Es el Pokémon más conocido y es considerado la mascota de la franquicia Pokémon.',
    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/25.png'
  },
  {
    id: '2',
    nombre: 'kakuna',
    descripcion: 'Kakuna es un Pokémon de tipo bicho/veneno introducido en la primera generación. Evoluciona de Weedle y evoluciona a Beedrill.',
    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/22.png'
  },
  {
    id: '3',
    nombre: 'beedrill',
    descripcion: 'Beedrill es un Pokémon de tipo bicho/veneno introducido en la primera generación. Es la evolución final de Weedle.',
    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/23.png'
  },
  {
    id: '4',
    nombre: 'metapod',
    descripcion: 'Metapod es un Pokémon de tipo bicho introducido en la primera generación. Evoluciona de Caterpie y evoluciona a Butterfree.',
    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/24.png'
  },
  {
    id: '5',
    nombre: 'rattata',
    descripcion: 'Rattata es un Pokémon de tipo normal introducido en la primera generación. Es conocido por su rápida reproducción y adaptabilidad.',
    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/19.png'
  }
]
</script>

<!-- Componente Padre -->
<template>
  <div>
     <!-- Pasando datos al componente hijo -->
    <CharacterList :personajes="personajes" />
  </div>
</template>

<style scoped>

</style>
