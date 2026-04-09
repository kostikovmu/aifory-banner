<script setup>
import { computed } from 'vue'

const props = defineProps({
  variant: {
    type: String,
    default: 'default',
  },
  ariaLabel: {
    type: String,
    default: '',
  },
})

const chipClass = computed(() => [
  'base-chip',
  {
    'base-chip--accent': props.variant === 'accent',
    'base-chip--square': props.variant === 'square',
    'base-chip--icon': props.variant === 'icon',
  },
])
</script>

<template>
  <button
    :class="chipClass"
    :aria-label="ariaLabel || undefined"
    type="button"
  >
    <slot />
  </button>
</template>

<style scoped src="./BaseChip.css"></style>
