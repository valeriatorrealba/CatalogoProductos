<script setup>
import { ref } from "vue";
import TarjetaProducto from "./TarjetaProducto.vue";
import DetalleProducto from "./DetalleProducto.vue";

const productos = ref([
    {
        id: 1,
        nombre: "Teclado Mecánico",
        precio: 25000,
        imagen: "https://cdn2.unrealengine.com/mechanical-keyboard-diagonal-4080x2295-d50ff434f19c.jpg",
        stock: true,
        descripcion: "Teclado mecánico retroiluminado RGB."
    },
    {
        id: 2,
        nombre: "Mouse Gamer",
        precio: 15000,
        imagen: "https://www.centec.cl/cdn/shop/files/original_09520838-c795-42fc-ac94-23fe4b2b259c_1800x.jpg?v=1752532252",
        stock: false,
        descripcion: "Mouse óptico con 6 botones programables."
    }
]);

const productoSeleccionado = ref(null);

function agregarAlCarrito(id) {
    console.log("Producto agregado al carrito con id:", id);
}

function verDetalle(producto) {
    productoSeleccionado.value = producto;
}
</script>

<template>
    <section>
        <h1>Catálogo de Productos</h1>

        <div class="catalogo">
            <TarjetaProducto
                v-for="producto in productos"
                :key="producto.id"
                :id="producto.id"
                :nombre="producto.nombre"
                :precio="producto.precio"
                :imagen="producto.imagen"
                :stock="producto.stock"
                :descripcion="producto.descripcion"
                @agregar-carrito="agregarAlCarrito"
                @ver-detalle="verDetalle"
            >
                <template #default>
                    <span v-if="producto.precio < 20000" class="oferta">¡En Oferta!</span>
                </template>
            </TarjetaProducto>
        </div>

        <DetalleProducto v-if="productoSeleccionado" :producto="productoSeleccionado" @cerrar="productoSeleccionado = null"/>
    </section>
</template>

<style scoped>
.catalogo {
    display: flex;
    gap: 1rem;
}
.oferta {
    color: red;
    font-weight: bold;
}
</style>
