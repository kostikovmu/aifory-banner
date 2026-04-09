<script setup>
import ArrowIcon from '../icons/arrow.vue'
import UsdIcon from '../icons/usd.vue'

defineProps({
  currency: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <button
    class="currency-chip"
    type="button"
  >
    <UsdIcon
      class="currency-chip__badge"
      aria-hidden="true"
    />
    <span>{{ currency }}</span>
    <ArrowIcon
      class="currency-chip__caret"
      aria-hidden="true"
    />
  </button>
</template>

<style scoped src="./CurrencyChip.css"></style>
