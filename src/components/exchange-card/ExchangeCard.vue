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

const emit = defineEmits(['update:value'])

const onInput = (event) => {
  emit('update:value', event.target.value)
}
</script>

<template>
  <div class="exchange-card">
    <div class="exchange-card__head">
      <span class="exchange-card__label">{{ label }}</span>
      <CurrencyChip :currency="currency" />
    </div>

    <input
      class="exchange-card__input"
      type="text"
      inputmode="decimal"
      :aria-label="label"
      :value="value"
      @input="onInput"
    />
  </div>
</template>

<style scoped src="./ExchangeCard.css"></style>
