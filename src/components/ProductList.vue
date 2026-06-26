<script setup>

import ProductCard from "./ProductCard.vue"

defineProps({

produits:Array

})

const emit = defineEmits([
  "addCart"
]) 

</script>

<template>

<div class="grid">

<ProductCard
v-for="produit in produits"
:key="produit.id"
:produit="produit"
@addCart="
emit('addCart',$event)
"
/>

</div>

</template>

<style scoped>

.grid{

display:grid;

grid-template-columns:

repeat(auto-fit,minmax(280px,1fr));

gap:25px;

padding:40px;

}

</style>