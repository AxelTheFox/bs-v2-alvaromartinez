<script setup>
import libros from './data/libros.json';
import ListaLibros from './components/ListaLibros.vue';

function agregarAlCarrito(libro) { console.log("Libro seleccionado:", libro.titulo) }
</script>

<template>
  <div class="container py-5">
    <h1 class="fw-bold mb-2">Nuestra biblioteca</h1>
    <p class="text-secondary mb-4">Bienvenido a nuestro catálogo de libros.</p>
    <ListaLibros :libros="libros" @agregar="agregarAlCarrito" />
  </div>
</template>
