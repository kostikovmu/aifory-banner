<script setup>
import StepsList from '../../components/steps-list/StepsList.vue'
import SuccessIcon from '../../components/icons/succsess.vue'
import TgIcon from '../../components/icons/tg.vue'

defineProps({
  steps: {
    type: Array,
    default: () => [],
  },
  titlePrimary: {
    type: String,
    required: true,
  },
  titleAccent: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  trustValue: {
    type: String,
    required: true,
  },
  trustText: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <section class="hero-content">
    <StepsList
      :items="steps"
      class="hero-content__steps"
    />

    <h1 class="hero-content__title">
      {{ titlePrimary }}
      <span>{{ titleAccent }}</span>
    </h1>

    <p class="hero-content__description">
      {{ description }}
    </p>

    <div class="hero-content__trust">
      <SuccessIcon
        class="hero-content__trust-badge"
        aria-hidden="true"
      />
      <strong>{{ trustValue }}</strong>
      <span>{{ trustText }}</span>
    </div>

    <a
      class="hero-content__cta"
      href="#"
    >
      <span>Оставить заявку</span>
      <span
        class="hero-content__cta-icon"
        aria-hidden="true"
      >
        <TgIcon />
      </span>
    </a>
  </section>
</template>

<style scoped src="./HeroContentWidget.css"></style>
