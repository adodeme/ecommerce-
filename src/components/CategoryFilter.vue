<script setup>

defineProps({

modelValue:String,

categories:Array

})

const emit = defineEmits([

"update:modelValue"

])

</script>

<template>

<select

:value="modelValue"

@change="
emit(
'update:modelValue',
$event.target.value
)
"

>

<option>

Toutes les catégories

</option>

<option

v-for="cat in categories"

:key="cat"

>

{{ cat }}

</option>

</select>

</template>

<style scoped>

select{

padding:15px;

margin-left:30px;

margin-bottom:25px;

border:none;

border-radius:12px;

box-shadow:0 8px 20px rgba(0,0,0,.08);

font-size:15px;

}

</style>