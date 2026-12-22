<script setup>
defineProps({ generos: { type: Array, required: true } })
const busqueda = defineModel('busqueda', { default: '' })
const genero = defineModel('genero', { default: 'Todos' })
const orden = defineModel('orden', { default: 'ninguno' })
</script>

<template>
    <div class="row g-3 mb-4">
        <!-- Buscador -->
        <div class="col-12 col-md-5">
            <label class="form-label fw-semibold">Buscar libro</label>
            <input v-model="busqueda" type="text" class="form-control" placeholder="Buscar por título o autor...">
        </div>
        <!-- Filtro por género -->
        <div class="col-12 col-md-3">
            <label class="form-label fw-semibold">Género</label>
            <select v-model="genero" class="form-select">
                <option value="Todos">Todos los géneros</option>
                <option v-for="g in generos" :key="g" :value="g">{{ g }}</option>
            </select>
        </div>
        <!-- Ordenación -->
        <div class="col-12 col-md-4">
            <label class="form-label fw-semibold">Ordenar por precio</label>
            <select v-model="orden" class="form-select">
                <option value="ninguno">Orden original</option>
                <option value="menor">Precio: menor a mayor</option>
                <option value="mayor">Precio: mayor a menor</option>
            </select>
        </div>
    </div>
</template>
