<template>
    <h3>Adicionar nova transação</h3>
    <form action="" id="form" @submit.prevent="onSubmit()">
        <div class="form-control">
            <label for="text">Texto:</label>
            <input type="text" id="text" v-model="text" placeholder="Digite o texto">
        </div>
        <div class="form-control">
            <label for="amount">Quantia <br/>(Negativo - Dispesa, Positivo - Renda)</label>
            <input type="number" v-model="amount" id="quantia" placeholder="Digite a quantia...">
        </div>
        <button class="btn">Adicionar Transação</button>
    </form>
</template>

<script setup>
import { ref } from 'vue';
import { useToast } from 'vue-toastification';

const text = ref('')
const amount = ref('')

const emit = defineEmits(['transactionSubmitted'])

const toast = useToast()

 const onSubmit = () => {
    if(!text.value || !amount.value) {
        toast.error('Os campos precisam estar preenchidos')
        return;
    }
    
    const transactionData = {
        text: text.value,
        amount: parseFloat(amount.value)
    }

    emit('transactionSubmitted', transactionData)

    text.value = '';
    amount.value = '';
 };
</script>