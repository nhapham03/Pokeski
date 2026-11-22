<script setup lang="ts">
import WeaknessList from "./components/counter/WeaknessList.vue";
</script>

<template>
  <WeaknessList :types="['Psychic']" />
  <WeaknessList :types="['Fire', 'Flying']" />
  <WeaknessList :types="['Ground', 'Ghost']" />
  <WeaknessList :types="[]" />
</template>
