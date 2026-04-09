<script setup>
import CurrencyChip from '../currency-chip/CurrencyChip.vue'

defineProps({
  label: {
    type: String,
    required: true,
  },
  value: {
    type: String,
    required: true,
  },
  currency: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <div class="exchange-card">
    <div class="exchange-card__head">
      <span class="exchange-card__label">{{ label }}</span>
      <CurrencyChip :currency="currency" />
    </div>

    <div class="exchange-card__value">
      {{ value }}
    </div>
  </div>
</template>

<style scoped src="./ExchangeCard.css"></style>
