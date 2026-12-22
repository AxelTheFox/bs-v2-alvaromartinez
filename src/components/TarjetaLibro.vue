<script setup>
defineProps({
    libro: {
        type: Object,
        required: true
    }
})

const emit = defineEmits(['agregar'])
</script>

<template>
    <div class="card h-100 border-0 shadow-sm">
        <img :src="libro.imagen" :alt="libro.titulo" class="card-img-top" style="height: 250px; object-fit: contain; padding: 15px;">
        <div class="card-body d-flex flex-column">
            <span class="badge text-bg-light align-self-start mb-2">{{ libro.genero }}</span>
            <h5 class="card-title">{{ libro.titulo }}</h5>
            <p class="text-secondary">{{ libro.autor }}</p>
            <div class="mt-auto">
                <p class="fs-5 fw-bold">{{ libro.precio.toFixed(2) }} €</p>
                <button class="btn btn-dark w-100" @click="emit('agregar', libro)">Añadir al carrito</button>
            </div>
        </div>
    </div>
</template>
