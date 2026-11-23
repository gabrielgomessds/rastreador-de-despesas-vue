<script setup>
    import Header from './components/Header.vue';
    import Balance from './components/Balance.vue';
    import IncomeExpenses from './components/IncomeExpenses.vue';
    import TransactionLists from './components/TransactionLists.vue';
    import AddTransaction from './components/AddTransaction.vue';
    import { ref,computed } from 'vue';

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

    
</script>

<template>
    <Header></Header>
    <div class="container">
        <Balance :total="total"/>
        <IncomeExpenses :income="+income" :expenses="+expenses"/>
        <TransactionLists :transactions="transactions" />
        <AddTransaction/>
    </div>
</template>

<style scoped>

</style>
