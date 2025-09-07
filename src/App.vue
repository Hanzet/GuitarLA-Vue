<script setup>
import { ref, onMounted, watch } from "vue";
import { db } from "./data/guitarras";
import Guitarra from "./components/Guitarra.vue";
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";

const guitarras = ref([]);
const carrito = ref([]); // Estado del carrito, utilizamos siempre value
const guitarra = ref({});

const guardarLocalStorage = () => {
  localStorage.setItem("carrito", JSON.stringify(carrito.value)); // Como tenemos un array, utilizamos JSON.stringify para convertir el array a un string
}

// Escuchamos el state del carrito y cuando cambie, guardamos el carrito en el localStorage
watch(carrito, () => {
  guardarLocalStorage();
}, { deep: true })

onMounted(() => {
  guitarras.value = db;
  guitarra.value = db[3];

  const carritoStorage = localStorage.getItem("carrito"); // Utilizamos getItem para obtener el carrito del localStorage
  if (carritoStorage) {
    carrito.value = JSON.parse(carritoStorage); // Utilizamos JSON.parse para convertir el string a un array
  }
});

/* Cada función cumple con una responsabilidad */

// Función para agregar guitarra al carrito
const agregarCarrito = (guitarra) => {
  // La guitarra es el objeto que viene del componente hijo
  const existeCarrito = carrito.value.findIndex(
    (producto) => producto.id === guitarra.id
  ); // Buscar si la guitarra ya existe en el carrito

  /* Explicación del contexto del carrito */
  // Cuando no existe un elemento en el carrito, existeCarrito es -1
  // Cuando existe un elemento en el carrito, existeCarrito es 0, porque es el primer elemento del carrito, es el indice 0
  // Cuando existe un elemento en el carrito, existeCarrito es 1, porque es el segundo elemento del carrito, es el indice 1
  // Utilizamos findIndex para buscar el indice de la guitarra en el carrito

  if (existeCarrito >= 0) {
    carrito.value[existeCarrito].cantidad++;
  } else {
    guitarra.cantidad = 1; // Agregar cantidad a la guitarra
    carrito.value.push(guitarra); // Agregar guitarra al carrito con push
  }
};

// Función para decrementar la cantidad de una guitarra en el carrito
const decrementarCantidad = (id) => {
  // id es el id de la guitarra que se quiere decrementar
  const index = carrito.value.findIndex((producto) => producto.id === id);
  if (carrito.value[index].cantidad <= 1) return; // Si la cantidad es 1 o menos, no se decrementa
  carrito.value[index].cantidad--;
};

// Función para incrementar la cantidad de una guitarra en el carrito
const incrementarCantidad = (id) => {
  // id es el id de la guitarra que se quiere incrementar
  const index = carrito.value.findIndex((producto) => producto.id === id);
  if (carrito.value[index].cantidad >= 5) return; // Si la cantidad es 5 o mas, no se incrementa
  carrito.value[index].cantidad++;
};

const eliminarProducto = (id) => {
  // Utilizamos filter para eliminar el producto del carrito (filter se encarga de filtrar los productos del carrito, en este caso, eliminamos los que sea diferente al id que se pasa como parametro )!= id)
  carrito.value = carrito.value.filter(producto => producto.id !== id);
};

const vaciarCarrito = () => {
  // Utilizamos [] para vaciar el carrito
  carrito.value = [];
}
</script>

<template>
  <Header
    :carritoProp="carrito"
    :guitarraProp="guitarra"
    @decrementar-cantidad="decrementarCantidad"
    @incrementar-cantidad="incrementarCantidad"
    @agregar-carrito="agregarCarrito"
    @eliminar-producto="eliminarProducto"
    @vaciar-carrito="vaciarCarrito"
  />
  <main class="container-xl mt-5">
    <h2 class="text-center">Nuestra Colección</h2>

    <div class="row mt-5">
      <Guitarra
        v-for="guitarra in guitarras"
        :guitarraProp="guitarra"
        @agregar-carrito="agregarCarrito"
      />
      <!-- FIN GUITARRA -->
    </div>
  </main>
  <Footer />
</template>
