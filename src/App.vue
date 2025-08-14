<template>
  <ParentComponent />
</template>

<script setup>
import { provide } from 'vue';
import ParentComponent from './components/ParentComponent.vue';

provide('themeColor', 'pink')

</script>

