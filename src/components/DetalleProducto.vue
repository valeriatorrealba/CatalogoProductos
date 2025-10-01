<script setup>
defineProps({
    producto: Object
});
</script>

<template>
    <div class="detalle">
        <h2>Detalle de: {{ producto.nombre }}</h2>
        <img :src="producto.imagen" alt="imagen detalle" class="detalle-img" />
        <p>{{ producto.descripcion }}</p>
        <p><strong>${{ producto.precio }}</strong></p>
        <button class="btn-cerrar" @click="$emit('cerrar')">Cerrar</button>
    </div>
</template>

<style scoped>
.detalle {
    border: 2px solid black;
    padding: 1rem;
    margin-top: 2rem;
    background: #f9f9f9;
    border-radius: 10px;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
    text-align: center;
}

.detalle-img {
    width: 100%;
    max-height: 250px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 1rem;
}

.btn-cerrar {
    background-color: #dc3545;
    border: none;
    color: white;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.2s ease;
}
.btn-cerrar:hover {
    background-color: #b02a37;
}
</style>
