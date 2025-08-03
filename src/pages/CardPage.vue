<script setup lang="ts">
import Card from '@/components/CardPage/Card.vue';


</script>

<template>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="true">
    <link href="https://fonts.googleapis.com/css2?family=Chewy&display=swap" rel="stylesheet">
    <div class="container">
        <Card />
    </div>
</template>


<style scoped lang="scss">
body {
    font-family: system-ui, sans-serif;
    background: linear-gradient(white, #efefef);
}

.container {
    perspective: 1500px;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}
</style>