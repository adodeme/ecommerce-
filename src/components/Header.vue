<script setup>

defineProps({
  total: Number
})

</script>

<template>

  <header class="header">

    <div class="logo">
      🛒 MiniShop
    </div>

    <nav>

      <a href="#">Accueil</a>

      <a href="#">Produits</a>

      <a href="#">

        🛒

        <span class="badge">

        {{ total }}

        </span>

       </a>

    </nav>

  </header>

</template>

<style scoped>

.header{

  display:flex;
  justify-content:space-between;
  align-items:center;

  padding:20px 40px;

  background:white;

  box-shadow:0 8px 25px rgba(0,0,0,.05);

}

.logo{

  font-size:28px;
  font-weight:bold;
  color:#2563eb;

}

nav{

  display:flex;
  gap:25px;

}

nav a{

  text-decoration:none;
  color:#334155;
  font-weight:600;

}

nav a:hover{

  color:#2563eb;

}

@media(max-width:768px){

  .header{

    flex-direction:column;
    gap:20px;

  }

}

</style>