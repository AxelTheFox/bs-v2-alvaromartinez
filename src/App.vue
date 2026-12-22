<script setup>
import { ref, computed } from 'vue';
import libros from './data/libros.json';
import Buscador from './components/Buscador.vue';
import ListaLibros from './components/ListaLibros.vue';

const busqueda = ref('')
const genero = ref('Todos')
const orden = ref('ninguno')

const generos = computed(() => { return [...new Set(libros.map(libro => libro.genero))].sort() })

const librosFiltrados = computed(() => {
  let resultado = libros.filter(libro => {
    const texto = busqueda.value.toLowerCase().trim()
    const coincideTexto = libro.titulo.toLowerCase().includes(texto) || libro.autor.toLowerCase().includes(texto)
    const coincideGenero =  genero.value === "Todos" || libro.genero === genero.value
    return coincideTexto && coincideGenero
  })

  if (orden.value === "menor") { resultado.sort((a, b) => a.precio - b.precio )}
  if (orden.value === "mayor") { resultado.sort((a, b) => b.precio - a.precio )}
  return resultado
})

function agregarAlCarrito(libro) { console.log("Libro seleccionado:", libro.titulo) }
</script>

<template>
  <div class="container py-5">
    <h1 class="fw-bold mb-2">Nuestra biblioteca</h1>
    <p class="text-secondary mb-4">Descubre tu próxima lectura favorita.</p>
    <Buscador v-model:busqueda="busqueda" v-model:genero="genero" v-model:orden="orden" :generos="generos" />
    <p class="text-secondary mb-3">{{ librosFiltrados.length }} libros encontrados</p>
    <ListaLibros v-if="librosFiltrados.length > 0" :libros="librosFiltrados" @agregar="agregarAlCarrito" />
    <div v-else class="text-center py-5">
      <h3>No hay resultados</h3>
      <p class="text-secondary">Prueba con otra búsqueda o selecciona otro género.</p>
    </div>
  </div>
</template>
