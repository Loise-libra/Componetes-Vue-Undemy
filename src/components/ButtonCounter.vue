<script setup>
import { ref } from 'vue';

const counter = ref(0);
const increment = () => {
    counter .value++;
}

</script>


<template>
    <button @click="increment"> Counter:{{ counter }}</button>

</template>
<style>
button {
    font-size: 20px;
    font-family: Arial, Helvetica, sans-serif;
    padding: 10px 20px;
    margin: 0 10px ;
    border-radius: 5px;
    background-color: rgb(77, 96, 244);
}

button:active {
    background-color: rgb(15, 59, 253);
}

</style>