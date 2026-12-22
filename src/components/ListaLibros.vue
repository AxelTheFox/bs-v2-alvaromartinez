<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
    libros: {
        type: Array,
        required: true
    }
})

const emit = defineEmits(['agregar'])
</script>

<template>
    <div class="row g-4">
        <div v-for="libro in libros" :key="libro.id" class="col-12 col-sm-6 col-lg-4 col-xl-3">
            <TarjetaLibro :libro="libro" @agregar="emit('agregar', $event)" />
        </div>
    </div>
</template>
