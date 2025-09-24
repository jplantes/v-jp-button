<template>
  <ButtonComponent @click-btn="hangleClick()" color="button-warning" text="Haceme Click" />
</template>

<script setup lang="ts">
import ButtonComponent from './components/ButtonComponent.vue';

const hangleClick = () => {
  console.log('Me hicieron click')
}

</script>

<style scoped></style>