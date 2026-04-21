<script setup>

import { onMounted, ref } from 'vue';

import BlogPost from './components/BlogPost.vue';
import PaginatePost from './components/PaginatePost.vue';
import LoadingSpinner from './components/LoadingSpinner.vue';

const posts = ref([]);
const postXPage = 10;
const inicio = ref(0);
const fin = ref(postXPage);
const loading = ref(true);

const favorito = ref("")
const cambiarFavorito = (title) => {
  favorito.value = title;
}
const previous = () => {
  inicio.value = inicio.value - postXPage;
  fin.value = fin.value - postXPage;
}

const next = () => {
  inicio.value = inicio.value + postXPage;
  fin.value = fin.value + postXPage;
}

//  se ejecuta despuel del montaje del componente
// forma tradicional de consumir la api con async await pero no es tan recomendable por el tema de la legibilidad del código, se recomienda usar la función fechData() que se encuentra al final del script
// onMounted(async () => {
//  // loading.value = true;
//   // consumo de api con fetch

//   try {
//     const res = await fetch('https://jsonplaceholder.typicode.com/posts')
//     posts.value = await res.json();
//   } catch (error) {
//     console.error('Error fetching posts:', error);
//   } finally {
//     setTimeout(() => {
//       loading.value = false;
//     }, 2000);
//   }

// })
// forma tradicional de consumir la api con promesas
// fetch('https://jsonplaceholder.typicode.com/posts')
//   .then((res) => res.json())
//   .then((data) => {
//     posts.value = data
//   })
//   .catch((err) => {
//     console.log(err);
//   })
//   // para cargar el loadin
//   .finally(() => {
//     setTimeout(() => {
//       loading.value = false;
//     }, 2000);


//   })

const fechData=async()=>{
    try {
    const res = await fetch('https://jsonplaceholder.typicode.com/posts')
    posts.value = await res.json();
  } catch (error) {
    console.error('Error fetching posts:', error);
  } finally {
    setTimeout(() => {
      loading.value = false;
    }, 2000);
  }
}
fechData();
</script>


<template>
  <LoadingSpinner v-if="loading" />
  <div class="container" v-else>
    <h1>APP</h1>

    <h2>Mi post Favorito: {{ favorito }}</h2>

    <PaginatePost @next="next" @previous="previous" :inicio="inicio" :fin="fin" :maxLength="posts.length"
      class="mb-2" />

    <BlogPost v-for="post in posts.slice(inicio, fin)" :key="post.id" :title="post.title" :id="post.id"
      :body="post.body" @cambiarFavorito="cambiarFavorito" />

  </div>

</template>