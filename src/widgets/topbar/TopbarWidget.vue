<script setup>
import AppBrand from '../../components/app-brand/AppBrand.vue'
import BaseChip from '../../components/base-chip/BaseChip.vue'
import ProfileIcon from '../../components/icons/profile.vue'

defineProps({
  menuItems: {
    type: Array,
    default: () => [],
  },
})
</script>

<template>
  <header class="topbar">
    <AppBrand />

    <nav
      class="topbar__nav"
      aria-label="Основная навигация"
    >
      <a
        v-for="item in menuItems"
        :key="item"
        href="#"
      >
        {{ item }}
      </a>
    </nav>

    <div class="topbar__actions">
      <BaseChip variant="accent">
        Создать кошелёк
      </BaseChip>

      <BaseChip variant="square">
        RU
      </BaseChip>

      <BaseChip
        variant="icon"
        aria-label="Профиль"
      >
        <ProfileIcon
          class="topbar__profile-icon"
          aria-hidden="true"
        />
      </BaseChip>
    </div>
  </header>
</template>

<style scoped src="./TopbarWidget.css"></style>
