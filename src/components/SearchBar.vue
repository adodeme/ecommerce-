<script setup>

defineProps({
  modelValue:String
})

const emit = defineEmits([
  "update:modelValue"
])

</script>

<template>

<div class="search">

<input

:value="modelValue"

@input="
emit(
'update:modelValue',
$event.target.value
)
"

placeholder="🔍 Rechercher un produit..."

>

</div>

</template>

<style scoped>

.search{

padding:30px;

}

input{

width:100%;

padding:16px;

border:none;

border-radius:15px;

font-size:16px;

box-shadow:0 8px 20px rgba(0,0,0,.08);

outline:none;

}

</style>