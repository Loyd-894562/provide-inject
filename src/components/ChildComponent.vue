<template>
    <p>Theme Color is: {{ themeColor }}</p>
</template>

<script setup>
import { inject } from 'vue';

const themeColor = inject('themeColor')
</script>