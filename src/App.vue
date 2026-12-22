<script setup>
import { ref, computed, watch } from 'vue';
import libros from './data/libros.json';
import Buscador from './components/Buscador.vue';
import ListaLibros from './components/ListaLibros.vue';
import Carrito from './components/Carrito.vue';

const busqueda = ref('')
const genero = ref('Todos')
const orden = ref('ninguno')

function cargarCarrito() {
  try {
    const guardado = localStorage.getItem('carrito')
    return guardado ? JSON.parse(guardado) : []
  } catch (error) {
    console.error('No se pudo recuperar el carrito:', error)
    return []
  }
}

const carrito = ref(cargarCarrito())
const paginaActual = ref(1)
const librosPorPagina = 8
watch(carrito, (nuevoCarrito) => { localStorage.setItem('carrito', JSON.stringify(nuevoCarrito)) }, { deep: true })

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

const totalPaginas = computed(() => { return Math.ceil(librosFiltrados.value.length / librosPorPagina) })
const librosPaginados = computed(() => {
  const inicio = (paginaActual.value - 1) * librosPorPagina
  const final = inicio + librosPorPagina
  return librosFiltrados.value.slice(inicio, final)
})

const paginas = computed(() => { return Array.from({ length: totalPaginas.value }, (_, indice) => indice + 1) })
function cambiarPagina(pagina) { paginaActual.value = pagina }

watch([busqueda, genero, orden], () => { paginaActual.value = 1 })

const cantidadTotal = computed(() => { return carrito.value.reduce((total, item) => total + item.cantidad, 0) })
const totalCarrito = computed(() => { return carrito.value.reduce((total, item) => total + item.precio * item.cantidad, 0) })

function agregarAlCarrito(libro) {
  const libroExistente = carrito.value.find(item => item.id === libro.id)
  if (libroExistente) libroExistente.cantidad++
  else carrito.value.push({ ...libro, cantidad: 1 })
}

function incrementarCantidad(id) {
  const item = carrito.value.find(libro => libro.id === id)
  if (item) item.cantidad++
}

function disminuirCantidad(id) {
  const item = carrito.value.find(libro => libro.id === id)
  if (item && item.cantidad > 1) item.cantidad--
  else eliminarDelCarrito(id)
}

function eliminarDelCarrito(id) {
  carrito.value = carrito.value.filter(item => item.id !== id)
}
</script>

<template>
  <div>
    <!-- Cabecera de la tienda -->
    <nav class="navbar navbar-dark bg-dark py-3">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#">Librería</a>
        <button class="btn btn-outline-light position-relative" type="button" data-bs-toggle="offcanvas" data-bs-target="#carritoOffcanvas">Mi carrito
          <span v-if="cantidadTotal > 0" class="badge bg-danger ms-2">{{ cantidadTotal }}</span>
        </button>
      </div>
    </nav>
    <!-- Catálogo -->
    <main class="container py-5">
      <h1 class="fw-bold mb-2">Nuestra biblioteca</h1>
      <p class="text-secondary mb-4">Descubre tu próxima lectura favorita.</p>
      <Buscador v-model:busqueda="busqueda" v-model:genero="genero" v-model:orden="orden" :generos="generos" />
      <p class="text-secondary mb-3">{{ librosFiltrados.length }} libros encontrados</p>
      <ListaLibros v-if="librosFiltrados.length > 0" :libros="librosPaginados" @agregar="agregarAlCarrito" />
        <nav v-if="totalPaginas > 1" class="mt-5" aria-label="Paginación del catálogo">
          <ul class="pagination justify-content-center">
            <li class="page-item" :class="{ disabled: paginaActual === 1 }">
              <button class="page-link" :disabled="paginaActual === 1" @click="cambiarPagina(paginaActual - 1)">Anterior</button>
            </li>
            <li v-for="pagina in paginas" :key="pagina" class="page-item" :class="{ active: paginaActual === pagina }">
              <button class="page-link" @click="cambiarPagina(pagina)">{{ pagina }}</button>
            </li>
            <li class="page-item" :class="{ disabled: paginaActual === totalPaginas }">
              <button class="page-link" :disabled="paginaActual === totalPaginas" @click="cambiarPagina(paginaActual + 1)">Siguiente</button>
            </li>
          </ul>
        </nav>
      <div v-else class="text-center py-5">
        <h3>No hay resultados</h3>
        <p class="text-secondary">Prueba con otra búsqueda o selecciona otro género.</p>
      </div>
    </main>
    <!-- Carrito lateral -->
    <Carrito :carrito="carrito" :total="totalCarrito" @incrementar="incrementarCantidad" @disminuir="disminuirCantidad" @eliminar="eliminarDelCarrito" />
  </div>
</template>
