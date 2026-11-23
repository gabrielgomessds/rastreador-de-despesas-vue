<script setup>
    import Header from './components/Header.vue';
    import Balance from './components/Balance.vue';
    import IncomeExpenses from './components/IncomeExpenses.vue';
    import TransactionLists from './components/TransactionLists.vue';
    import AddTransaction from './components/AddTransaction.vue';
    import { ref,computed } from 'vue';
    import { useToast } from 'vue-toastification';

    const toast = useToast()
    const transactions = ref([
    { id: 1, text: 'Leite', amount: -22.99 },
    { id: 2, text: 'Café', amount: 22.99 },
    { id: 3, text: 'Açúcar', amount: 22.99 },
    { id: 4, text: 'Sal', amount: 22.99 },
]);

//Pega o Total
const total = computed(() => {
    return transactions.value.reduce((acc, transaction) => {
        return acc + transaction.amount
    }, 0)
});

//Pega a Quantia
const income = computed(() => {
    return transactions.value
    .filter((transaction)=> transaction.amount > 0)
    .reduce((acc, transaction) => {
        return acc + transaction.amount
    }, 0).toFixed(2)
});

//Pega as despesas
const expenses = computed(() => {
    return transactions.value
    .filter((transaction)=> transaction.amount < 0)
    .reduce((acc, transaction) => {
        return acc + transaction.amount
    }, 0).toFixed(2)
});

//Adicionar transação
const handleTransactionSubmitted = (transactionData) => {
    transactions.value.push({
        id:generateUniqueId(),
        text: transactionData.text,
        amount: transactionData.amount,
    });

    toast.success('Transação adicionada')
}

// Excluir transação
const handleTransactionDelete = (id) => {
    transactions.value = transactions.value.filter(
        (transaction) => transaction.id !== id);

        toast.success('Transação excluida com sucesso')
}

// Gera um ID unico
const generateUniqueId = () => {
    return Math.floor(Math.random() * 100000)
}
    
</script>

<template>
    <Header></Header>
    <div class="container">
        <Balance :total="+total"/>
        <IncomeExpenses :income="+income" :expenses="+expenses"/>
        <TransactionLists :transactions="transactions" @transactionDelete="handleTransactionDelete" />
        <AddTransaction @transactionSubmitted="handleTransactionSubmitted"/>
    </div>
</template>

<style scoped>

</style>
