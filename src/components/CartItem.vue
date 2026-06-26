<script setup>

defineProps({
  produit: Object
})

const emit = defineEmits([
  "plus",
  "moins",
  "supprimer"
])

</script>

<template>

<div class="cart-item">

  <img
    :src="produit.image"
    :alt="produit.nom"
  >

  <div class="infos">

    <h4>{{ produit.nom }}</h4>

    <p>
      {{ produit.prix.toLocaleString() }} FCFA
    </p>

    <div class="actions">

      <button
        @click="emit('moins', produit.id)"
      >
        -
      </button>

      <span>{{ produit.quantite }}</span>

      <button
        @click="emit('plus', produit.id)"
      >
        +
      </button>

    </div>

  </div>

  <button
    class="delete"
    @click="emit('supprimer', produit.id)"
  >
    🗑
  </button>

</div>

</template>

<style scoped>

.cart-item{

display:flex;

gap:15px;

align-items:center;

margin-bottom:20px;

}

img{

width:80px;

height:80px;

border-radius:10px;

object-fit:cover;

}

.infos{

flex:1;

}

.actions{

display:flex;

gap:10px;

align-items:center;

margin-top:10px;

}

.actions button{

width:30px;

height:30px;

border:none;

background:#2563eb;

color:white;

border-radius:50%;

cursor:pointer;

}

.delete{

border:none;

background:#ef4444;

color:white;

padding:10px;

border-radius:10px;

cursor:pointer;

}

</style>