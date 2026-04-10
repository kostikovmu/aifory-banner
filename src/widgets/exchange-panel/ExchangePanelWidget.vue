<script setup>
import ExchangeCard from '../../components/exchange-card/ExchangeCard.vue'

defineProps({
  currency: {
    type: String,
    required: true,
  },
  give: {
    type: String,
    required: true,
  },
  receive: {
    type: String,
    required: true,
  },
  details: {
    type: Array,
    default: () => [],
  },
  telegram: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['update:give', 'update:receive', 'update:telegram'])

const onGiveInput = (value) => {
  emit('update:give', value)
}

const onReceiveInput = (value) => {
  emit('update:receive', value)
}

const onTelegramInput = (event) => {
  emit('update:telegram', event.target.value)
}
</script>

<template>
  <section
    class="exchange-panel"
    aria-label="Форма расчета"
  >
    <ExchangeCard
      label="Я отдаю"
      :value="give"
      :currency="currency"
      @update:value="onGiveInput"
    />

    <ExchangeCard
      label="Я получаю"
      :value="receive"
      :currency="currency"
      @update:value="onReceiveInput"
    />

    <div class="exchange-panel__details">
      <div
        v-for="item in details"
        :key="item.label"
        class="exchange-panel__row"
      >
        <span>{{ item.label }}</span>
        <span>{{ item.value }}</span>
      </div>

      <input
        class="exchange-panel__input"
        type="text"
        placeholder="Ваш Telegram *"
        :value="telegram"
        @input="onTelegramInput"
      />

      <button
        class="exchange-panel__submit"
        type="button"
      >
        Отправить
      </button>
    </div>
  </section>
</template>

<style scoped src="./ExchangePanelWidget.css"></style>
