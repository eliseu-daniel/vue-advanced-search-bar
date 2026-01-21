
<template>
  <div class="barraAvancada">
  <button @click="isBarraAvancadaOpen = true">Pesquisa Avançada</button>
    <BarraAvancada 
    :modelValue="isBarraAvancadaOpen"
    @update:modelValue="MostrarBarra"

    title1 ="teste1" 
    title2="teste2" 
    title3 ="teste3"
    title4 ="teste4"
    title5 ="teste5"
    title6 ="teste6"/>
  </div>
</template>

<script setup lang="ts">
  import BarraAvancada from "./components/BarraAvancada.vue"
  import {ref, watch} from "vue"

  const isBarraAvancadaOpen = ref<boolean>(false)
 
    //recebe o true do botao e envia para o filho, assim o component aparecendo
  const MostrarBarra = (open:boolean) => {
    isBarraAvancadaOpen.value = open
  }

  watch(isBarraAvancadaOpen, (novo, antigo) => {
    console.log("Valor atual: ", antigo, " Novo valor: ", novo)
  })

</script>


<style scoped>
  .barraAvancada{
    display: flex;
    justify-content: flex-end;
    height: 100vh;
  }

  button{
    display: flex;
    justify-content: flex-end;
    align-items: center;
    background-color: darkcyan;
    color: white;
    height: 40px;
    padding: 20px;
    border: none;
  }
  button:hover{
    cursor: pointer;
    background-color: rgb(0, 204, 204);
  }
</style>
