<script setup>
import { reactive } from 'vue'
import LogoIcon from './components/icons/logo.vue'
import ProfileIcon from './components/icons/profile.vue'
import SuccessIcon from './components/icons/succsess.vue'
import TgIcon from './components/icons/tg.vue'
import ArrowIcon from './components/icons/arrow.vue'
import UsdIcon from './components/icons/usd.vue'

const menuItems = [
  'Обмен криптовалюты',
  'Международные платежи',
  'Виртуальные карты',
  'Steam',
]

const steps = ['стр 1', 'стр 2', 'стр 3', 'стр 4']

const description =
  'Оплатите инвойс за автомобиль быстро и безопасно в любую страну мира. Мы проводим международные переводы для покупки авто с аукционов, автосалонов и частных продавцов. Гарантируем точность реквизитов, прозрачность и надежность каждой сделки.'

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
  <div class="page-shell">
    <main class="hero">
      <header class="topbar">
        <a class="brand" href="/" aria-label="Aifory Pro">
          <LogoIcon class="brand__mark" aria-hidden="true" />
          <span class="brand__text">
            <span>AIFORY</span>
            <span>PRO</span>
          </span>
        </a>

        <nav class="topbar__nav" aria-label="Основная навигация">
          <a
            v-for="item in menuItems"
            :key="item"
            href="#"
          >
            {{ item }}
          </a>
        </nav>

        <div class="topbar__actions">
          <button class="chip chip--accent" type="button">
            Создать кошелёк
          </button>
          <button class="chip chip--compact" type="button">RU</button>
          <button
            class="chip chip--icon"
            type="button"
            aria-label="Профиль"
          >
            <ProfileIcon class="profile-icon" aria-hidden="true" />
          </button>
        </div>
      </header>

      <div class="hero__layout">
        <section class="hero__content">
          <div class="steps" aria-label="Шаги">
            <span
              v-for="step in steps"
              :key="step"
            >
              {{ step }}
            </span>
          </div>

          <h1 class="hero__title">
            Оплата инвойса
            <span>за автомобиль</span>
          </h1>

          <p class="hero__description">
            {{ description }}
          </p>

          <div class="hero__trust">
            <SuccessIcon class="hero__trust-badge" aria-hidden="true" />
            <strong>40 000</strong>
            <span>успешных сделок доверили AiforyPro</span>
          </div>

          <a class="hero__cta" href="#">
            <span>Оставить заявку</span>
            <span class="hero__cta-icon" aria-hidden="true">
              <TgIcon />
            </span>
          </a>
        </section>

        <section class="exchange-panel" aria-label="Форма расчета">
          <div class="exchange-card">
            <div class="exchange-card__head">
              <span class="exchange-card__label">Я отдаю</span>
              <button class="currency-chip" type="button">
                <UsdIcon class="currency-chip__badge" aria-hidden="true" />
                <span>{{ form.currency }}</span>
                <ArrowIcon class="currency-chip__caret" aria-hidden="true" />
              </button>
            </div>
            <div class="exchange-card__value">
              {{ form.give }}
            </div>
          </div>

          <div class="exchange-card">
            <div class="exchange-card__head">
              <span class="exchange-card__label">Я получаю</span>
              <button class="currency-chip" type="button">
                <UsdIcon class="currency-chip__badge" aria-hidden="true" />
                <span>{{ form.currency }}</span>
                <ArrowIcon class="currency-chip__caret" aria-hidden="true" />
              </button>
            </div>
            <div class="exchange-card__value">
              {{ form.receive }}
            </div>
          </div>

          <div class="exchange-details">
            <div
              v-for="item in details"
              :key="item.label"
              class="exchange-details__row"
            >
              <span>{{ item.label }}</span>
              <span>{{ item.value }}</span>
            </div>

            <input
              v-model="form.telegram"
              class="exchange-details__input"
              type="text"
              placeholder="Ваш Telegram *"
            />

            <button class="exchange-details__submit" type="button">
              Отправить
            </button>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>
