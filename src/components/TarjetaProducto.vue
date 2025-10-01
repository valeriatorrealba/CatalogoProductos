<script setup>
import { onMounted, onBeforeUnmount, onBeforeMount } from "vue";

const props = defineProps({
    id: Number,
    nombre: String,
    precio: Number,
    imagen: String,
    stock: Boolean,
    descripcion: String
});

const emit = defineEmits(["agregar-carrito", "ver-detalle"]);

function emitirAgregar() {
    emit("agregar-carrito", props.id);
}

function emitirDetalle() {
    emit("ver-detalle", props);
}

onBeforeMount(() => {
    console.log(`Antes de montar producto: ${props.nombre}`);
});
onMounted(() => {
    console.log(`Componente montado: ${props.nombre}`);
});
onBeforeUnmount(() => {
    console.log(`Componente destruido: ${props.nombre}`);
});
</script>

<template>
    <article :class="{ 'sin-stock': !stock }" class="tarjeta">
        <img :src="imagen" alt="imagen producto" class="producto-img" />
        <h2>{{ nombre }}</h2>
        <p>{{ descripcion }}</p>
        <p><strong>${{ precio }}</strong></p>
        <p v-if="stock">Disponible</p>
        <p v-else>Sin stock</p>

        <slot></slot>

        <div class="acciones">
            <button class="btn btn-agregar" @click="emitirAgregar">Agregar al carrito</button>
            <button class="btn btn-detalle" @click="emitirDetalle">Ver detalle</button>
        </div>
    </article>
</template>

<style scoped>
.tarjeta {
    border: 1px solid #ddd;
    padding: 1rem;
    border-radius: 8px;
    width: 230px;
    text-align: center;
    display: flex;
    flex-direction: column;
    height: 380px; 
}

.producto-img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 0.5rem;
}

h2 {
    font-size: 1.1rem;
    margin: 0.4rem 0;
}

p {
    margin: 0.2rem 0;
    line-height: 1.3;
}

.sin-stock {
    opacity: 0.5;
}

.acciones {
    margin-top: auto;
    display: flex;
    gap: 0.5rem;
}

.btn {
    flex: 1;
    padding: 0.4rem 0.6rem;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    color: white;
    font-weight: bold;
    transition: 0.2s ease;
}

.btn-agregar {
    background-color: #28a745;
}
.btn-agregar:hover {
    background-color: #218838;
}

.btn-detalle {
    background-color: #007bff;
}
.btn-detalle:hover {
    background-color: #0056b3;
}
</style>

