<script setup>
import { reactive } from 'vue'
import TopbarWidget from '../widgets/topbar/TopbarWidget.vue'
import HeroContentWidget from '../widgets/hero-content/HeroContentWidget.vue'
import ExchangePanelWidget from '../widgets/exchange-panel/ExchangePanelWidget.vue'

const menuItems = [
  'Обмен криптовалюты',
  'Международные платежи',
  'Виртуальные карты',
  'Steam',
]

const steps = ['стр 1', 'стр 2', 'стр 3', 'стр 4']

const hero = {
  titlePrimary: 'Оплата инвойса',
  titleAccent: 'за автомобиль',
  description:
    'Оплатите инвойс за автомобиль быстро и безопасно в любую страну мира. Мы проводим международные переводы для покупки авто с аукционов, автосалонов и частных продавцов. Гарантируем точность реквизитов, прозрачность и надежность каждой сделки.',
  trustValue: '40 000',
  trustText: 'успешных сделок доверили AiforyPro',
}

const details = [
  { label: 'Комиссия за перевод', value: 'от 0.5%' },
  { label: 'Текущий курс', value: '12%' },
  { label: 'Зачисление', value: 'До 3 дней' },
]

const form = reactive({
  currency: 'USD',
  give: '104 000 000',
  receive: '1',
  telegram: '',
})
</script>

<template>
  <div class="app-shell">
    <main class="app-hero">
      <TopbarWidget
        :menu-items="menuItems"
        class="app-hero__topbar"
      />

      <div class="app-hero__layout">
        <HeroContentWidget
          :steps="steps"
          :title-primary="hero.titlePrimary"
          :title-accent="hero.titleAccent"
          :description="hero.description"
          :trust-value="hero.trustValue"
          :trust-text="hero.trustText"
        />

        <ExchangePanelWidget
          :currency="form.currency"
          :give="form.give"
          :receive="form.receive"
          :details="details"
          :telegram="form.telegram"
          @update:give="form.give = $event"
          @update:receive="form.receive = $event"
          @update:telegram="form.telegram = $event"
        />
      </div>
    </main>
  </div>
</template>

<style scoped src="./App.css"></style>
