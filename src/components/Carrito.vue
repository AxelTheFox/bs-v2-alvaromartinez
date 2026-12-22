
<script setup>
defineProps({ carrito: { type: Array, required: true }, total: { type: Number, required: true } })
const emit = defineEmits(['incrementar', 'decrementar', 'eliminar'])
</script>

<template>
    <div class="offcanvas offcanvas-end" tabindex="-1" id="carritoOffcanvas" aria-labelledby="carritoTitulo">
    <!-- Cabecera -->
        <div class="offcanvas-header border-bottom">
            <h5 class="offcanvas-title fw-bold" id="carritoTitulo">Mi carrito</h5>
            <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Cerrar"></button>
        </div>
        <!-- Contenido -->
        <div class="offcanvas-body">
            <!-- Carrito vacío -->
            <div v-if="carrito.length === 0" class="text-center py-5">
                <h5>Tu carrito está vacío</h5>
                <p class="text-secondary">Añade algún libro para empezar.</p>
            </div>
            <!-- Libros del carrito -->
            <div v-else>
                <div v-for="item in carrito" :key="item.id" class="d-flex gap-3 border-bottom py-3">
                <!-- Portada -->
                    <img :src="item.imagen" :alt="item.titulo" style="width: 75px; height: 110px; object-fit: contain;">
                    <!-- Información -->
                    <div class="flex-grow-1">
                        <h6 class="fw-bold">{{ item.titulo }}</h6>
                        <p class="text-secondary small mb-2">{{ item.precio.toFixed(2) }} € / unidad</p>
                        <!-- Cantidades -->
                        <div class="d-flex align-items-center gap-2">
                            <button class="btn btn-sm btn-outline-dark" @click="emit('disminuir', item.id)">-</button>
                            <span class="fw-bold">{{ item.cantidad }}</span>
                            <button class="btn btn-sm btn-outline-dark" @click="emit('incrementar', item.id)">+</button>
                            <button class="btn btn-sm btn-outline-danger ms-auto" @click="emit('eliminar', item.id)">Eliminar</button>
                        </div>
                        <p class="fw-bold mt-2 mb-0">{{ (item.precio * item.cantidad).toFixed(2) }} €</p>
                    </div>
                </div>
            </div>
        </div>
        <!-- Total -->
        <div v-if="carrito.length > 0" class="border-top p-3">
            <div class="d-flex justify-content-between mb-3">
                <span class="fw-bold">Total:</span>
                <span class="fs-5 fw-bold">{{ total.toFixed(2) }} €</span>
            </div>
            <button class="btn btn-dark w-100">Continuar comprando</button>
        </div>
    </div>
</template>