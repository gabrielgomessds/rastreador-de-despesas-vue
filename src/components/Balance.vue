<template>
    <h4>Seus Balanços</h4>
    <h1 id="balance">R${{ total.toFixed(2) }}</h1>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
    total:{
        type:Number,
        required:true
    }
});
</script>