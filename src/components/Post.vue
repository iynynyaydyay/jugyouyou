<script setup lang="ts">
defineProps(['title', "image"])

</script>

<style scoped>
    div {
        border: 1px solid #0cc;
        padding: 10px;
        margin: 10px;
    }
    img {
        width: 100px;
        height: 100px;
    }
</style>

<template>
    <div>
       <img :src="image" :alt="title" />
       <dev>{{ title }}</dev>
    </div>
</template>
