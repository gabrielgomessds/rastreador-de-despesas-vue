<script setup>
    import Header from './components/Header.vue';
    import Balance from './components/Balance.vue';
    import IncomeExpenses from './components/IncomeExpenses.vue';
    import TransactionLists from './components/TransactionLists.vue';
    import AddTransaction from './components/AddTransaction.vue';

    
</script>

<template>
    <Header></Header>
    <div class="container">
        <Balance/>
        <IncomeExpenses/>
        <TransactionLists/>
        <AddTransaction/>
    </div>
</template>

<style scoped>

</style>
