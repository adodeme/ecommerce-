<script setup>
import { ref, computed } from "vue"
import Swal from "sweetalert2"
import SearchBar from "./components/SearchBar.vue"

import CategoryFilter
from "./components/CategoryFilter.vue"
import Header from "./components/Header.vue"
import ProductList from "./components/ProductList.vue"
import Cart from "./components/Cart.vue"

import produits from "./data/products"
const recherche = ref("")

const categorie = ref(
""
)
const panier = ref([]) 

const nombreArticles = computed(()=>{

  return panier.value.reduce(

    (total,produit)=>

      total+produit.quantite,

    0

  )

}) 

const categories = [

...new Set(

produits.map(

p=>p.categorie

)

)

]

const produitsFiltres = computed(()=>{

return produits.filter(produit=>{

const rechercheOK=

produit.nom
.toLowerCase()

.includes(

recherche.value
.toLowerCase()

)

const categorieOK=

categorie.value===""

||

categorie.value===

"Toutes les catégories"

||

produit.categorie===

categorie.value

return rechercheOK && categorieOK

})

})

function ajouterAuPanier(produit){

  const existe = panier.value.find(
    p => p.id === produit.id
  )

  if(existe){

    existe.quantite++

  }else{

    panier.value.push({
      ...produit,
      quantite:1
    })

  }

  Swal.fire({
    icon:"success",
    title:"Produit ajouté au panier",
    timer:1200,
    showConfirmButton:false
  })

}

function augmenter(id){

const produit=

panier.value.find(

p=>p.id===id

)

produit.quantite++

}

function diminuer(id){

const produit=

panier.value.find(

p=>p.id===id

)

if(produit.quantite>1){

produit.quantite--

}

}

function supprimerProduit(id){

panier.value=

panier.value.filter(

p=>p.id!==id

)

}

const totalPanier=computed(()=>{

return panier.value.reduce(

(total,produit)=>

total+

produit.prix*

produit.quantite,

0

)

})

</script>

<template>

<div class="container">

<Header
:total="nombreArticles"
/>

<SearchBar

v-model="recherche"

/>

<CategoryFilter

v-model="categorie"

:categories="categories"

/>

<ProductList

:produits="produitsFiltres"

@addCart="ajouterAuPanier"

/>

<Cart

:panier="panier"

:total="totalPanier"

@plus="augmenter"

@moins="diminuer"

@supprimer="supprimerProduit"

/>

</div>

</template>