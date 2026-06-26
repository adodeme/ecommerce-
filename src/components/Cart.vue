<script setup>

import CartItem from "./CartItem.vue"

defineProps({
  panier:Array,
  total:Number
})

const emit = defineEmits([
  "plus",
  "moins",
  "supprimer"
])

</script>

<template>

<div class="cart">

<h2>

🛒 Mon panier

</h2>

<CartItem

v-for="produit in panier"

:key="produit.id"

:produit="produit"

@plus="emit('plus',$event)"

@moins="emit('moins',$event)"

@supprimer="emit('supprimer',$event)"

/>

<h3>

Total :

{{ total.toLocaleString() }}

FCFA

</h3>

</div>

</template>

<style scoped>

.cart{

background:white;

padding:25px;

border-radius:20px;

margin:30px;

box-shadow:0 10px 25px rgba(0,0,0,.08);

}

</style>