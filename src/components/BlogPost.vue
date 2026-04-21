<script setup>

// const props=defineProps(['title', 'id', 'body', 'colorText']);
// console.log(props);
// tipos de props : String, Number, Boolean, Array, Object,Date,  Function, Symbol,  BigInt
defineProps({
    title: String,
    id: Number,
    body: {
        type: String,
        default: 'No hay descripción'
    }
  
});

// cuando ban a ser personalizados se utiliza el emit para enviar eventos al padre

const emit = defineEmits(['cambiarFavorito']);
// emit('cambiarFavoritoNombre', title)

</script>
<template>

    <div class="card">
        <div class="card-body">

            <h5 class="card-title" >{{ id }} - {{ title }}</h5>
            <p class="card-text">{{ body }}</p>
            <button @click="emit('cambiarFavorito', title)"
            class="btn btn-outline-primary">favoritos </button>
        </div>
    </div>

</template>