<script setup>

defineProps({
  produit:Object
})

const emit = defineEmits([
  "addCart"
])

</script>

<template>

<div class="card">

<img
:src="produit.image"
:alt="produit.nom"
>

<h3>

{{ produit.nom }}

</h3>

<p class="categorie">

{{ produit.categorie }}

</p>

<div class="bottom">

<span class="prix">

{{ produit.prix.toLocaleString() }} FCFA

</span>

<span>

⭐ {{ produit.note }}

</span>

</div>

<button
@click="emit('addCart',produit)"
>

Ajouter au panier

</button>

</div>

</template>

<style scoped>

.card{

background:white;

border-radius:18px;

overflow:hidden;

box-shadow:0 10px 25px rgba(0,0,0,.08);

transition:.3s;

}

.card:hover{

transform:translateY(-8px);

}

img{

width:100%;

height:230px;

object-fit:cover;

}

h3{

padding:15px 15px 5px;

}

.categorie{

padding:0 15px;

color:#64748b;

}

.bottom{

display:flex;

justify-content:space-between;

padding:20px 15px;

font-weight:bold;

}

.prix{

color:#2563eb;

}

button{

width:100%;

padding:15px;

border:none;

background:#2563eb;

color:white;

cursor:pointer;

font-size:16px;

}

button:hover{

background:#1d4ed8;

}

</style>