<script setup>
defineProps({
  items: {
    type: Array,
    default: () => [],
  },
})
</script>

<template>
  <div
    class="steps-list"
    aria-label="Шаги"
  >
    <span
      v-for="item in items"
      :key="item"
    >
      {{ item }}
    </span>
  </div>
</template>

<style scoped src="./StepsList.css"></style>
