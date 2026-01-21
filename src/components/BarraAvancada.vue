<template>
    <!-- renderiza o componente so quando for passado true para o v-if -->
        <div class="label" v-if="isOpen">
            <div class="close">
                <!-- fico esperando minha função de click ser executada pelo pai apartir do emit -->
                <button @click="isClose">X</button>
            </div>
            <label >{{ title1 }}</label>
            <input type="text" />
            <label >{{ title2 }}</label>
            <input type="text" />
            <label >{{ title3 }}</label>
            <input type="text" />
            <label >{{ title4 }}</label>
            <input type="text" />
            <label >{{ title5 }}</label>
            <input type="text" />
            <label >{{ title6 }}</label>
            <input type="text" />
            <button type="button">Pesquisar</button>
        </div>

</template>

<script setup lang="ts">
    import { computed, watch } from 'vue'

    const props = defineProps<{
        title1: string
        title2: string
        title3: string
        title4: string
        title5: string
        title6: string
        modelValue:boolean
    }>()

    //to enviando um evento para o pai com nome de update:modelValue que recebe um boolean
    const emit = defineEmits<{
        (event: 'update:modelValue', value:boolean):void
    }>()
    
    // aqui ele altera conforme clique do pai, nao necessariamente precisa passar true ou false para ele fechar
    // so precisa passar false se for usar um botao especifico de fechar
    const isOpen = computed({
        get: () => props.modelValue,
        set: (novoValor:boolean) => emit('update:modelValue', novoValor)
    })

    //ao chamar a função envia o aviso para o pai de que quer mudar o estado do componente para fechado
    function isClose(){
        isOpen.value = false
    }

    // função para observar qual o valor que foi passado para o modelValue
    watch(() => props.modelValue, (novoValor, antigoValor) => {
        console.log('O valor mudou de', antigoValor, 'para', novoValor)
    })

</script>

<style scoped>
    .label{
        display: flex;
        flex-direction: column; 
        width: 300px;
        padding: 20px;
        background-color: gray;
    }

    label{
        padding: 5px;
    }

    input{
        padding: 5px;
        
    }

    button{
        padding: 5px;
        margin: 5px;
        border: none;
        background-color: blanchedalmond;
    }

    button:hover{
        cursor: pointer;
        background-color: rgb(207, 191, 166);
        border: 1px solid ;
        color: white;
    }

</style>