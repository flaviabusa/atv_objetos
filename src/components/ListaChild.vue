<script setup>
    defineProps(['desc', 'status', 'estilo'])
    import ButtonChild from './ButtonChild.vue';

    
</script>

<template>
    <li>
        {{ desc }}
        <ButtonChild>Editar</ButtonChild>
    </li>
</template>

<style scoped>

</style>