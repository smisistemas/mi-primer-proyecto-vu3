<script setup>
  import {ref, computed} from 'vue'

  const name = "Vue dinamico";

  let counter = ref(0);
  const arrayFavoritos= ref([]);

  const add = () => {
    arrayFavoritos.value.push(counter.value);
  }

  const bloquearBotonAdd = computed(()=>{
    const numSearch = arrayFavoritos.value.find((num) => num === counter.value);
    console.log(numSearch);
    //if(numSearch === 0) return true;
    //return numSearch ? true : false;
    return numSearch || numSearch===0; 
  });

  const increment = () =>{
    counter.value++;
  }

  const decrement = () =>{
      counter.value--;
  }

  const reset = () =>{
    counter.value = 0;
  }

  const classCounter = computed(()=>{
    if(counter.value === 0)
      return 'zeros'
    if(counter.value > 0)
      return 'positivos'
    if(counter.value <0 )
      return 'negativos'
  })
</script>

<template>
  <div class="container text-center">
    <h1> Hola {{ name.toUpperCase() }} </h1>
    <h2 v-bind:class="classCounter">{{ counter }}</h2>
    <div class="btn-group">
      <button @click="increment" class="btn btn-success" >Aumentar</button>
      <button @click="decrement" class="btn btn-danger">Disminuir</button>
      <button @click="reset" class="btn btn-secondary">Reset</button> 
      <button @click="add" class="btn btn-primary" v-bind:disabled="bloquearBotonAdd">Agregar</button>
    </div>
    <ul class="list-group mt-4">
      <li class="list-group-item" v-for="(num, index) in arrayFavoritos" :key="index">
        {{ num }}
      </li>
    </ul>
    
  </div>
</template>

  <style>
  h1{
    color: red;
  }
  .positivos{
    color: green;
  }

  .negativos{
    color: red;
  }

  .zeros{
    color: black;
  }
</style>