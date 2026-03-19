<script setup>
import { ref } from 'vue'
import menu from './data/menu.json'

const MAPS_URL = 'https://maps.app.goo.gl/jSMfv6VcmaoMdPXz8'

const categories = [
  {
    key: 'kahvalti',
    label: 'Kahvaltı',
    cover: 'https://images.unsplash.com/photo-1533089860892-a7c6f0a88666?w=600&h=400&fit=crop&q=80',
  },
  {
    key: 'ana_yemekler',
    label: 'Ana Yemekler',
    cover: 'https://images.unsplash.com/photo-1600891964092-4316c288032e?w=600&h=400&fit=crop&q=80',
  },
  {
    key: 'salatalar',
    label: 'Salatalar',
    cover: 'https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=600&h=400&fit=crop&q=80',
  },
  {
    key: 'icecekler',
    label: 'İçecekler',
    cover: '/icecekler.png',
  },
]

const active = ref(null)

function formatPrice(n) {
  return new Intl.NumberFormat('tr-TR').format(n) + ' ₺'
}

function open(key) {
  active.value = key
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function back() {
  active.value = null
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function activeLabel() {
  return categories.find(c => c.key === active.value)?.label ?? ''
}

function activeItems() {
  const key = active.value
  if (!key) return []
  if (key === 'icecekler') return null
  return menu[key] ?? []
}
</script>

<template>
  <div class="page">
    <!-- ─── Header ─── -->
    <header class="header">
      <img class="logo" src="/logo.png" alt="Hünkar Restoran" />
    </header>

    <!-- ═══ HOME: Category Grid ═══ -->
    <template v-if="!active">
      <h2 class="grid-title">MENÜLER</h2>
      <div class="grid">
        <button
          v-for="cat in categories"
          :key="cat.key"
          class="cat-card"
          @click="open(cat.key)"
        >
          <img class="cat-img" :src="cat.cover" :alt="cat.label" loading="lazy" />
          <span class="cat-label">{{ cat.label }}</span>
        </button>
      </div>
    </template>

    <!-- ═══ DETAIL: Item List ═══ -->
    <template v-if="active">
      <div class="detail-header">
        <button class="back-btn" @click="back" aria-label="Geri">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24"
            fill="none" stroke="currentColor" stroke-width="2.5"
            stroke-linecap="round" stroke-linejoin="round">
            <polyline points="15 18 9 12 15 6"/>
          </svg>
        </button>
        <h2 class="detail-title">{{ activeLabel() }}</h2>
      </div>

      <main class="main">
        <!-- Flat categories -->
        <ul v-if="activeItems()" class="items">
          <li v-for="(row, i) in activeItems()" :key="i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>

        <!-- İçecekler (nested) -->
        <template v-if="active === 'icecekler'">
          <div class="drink-header">
            <span class="drink-icon">🧊</span>
            <h3 class="sub-title">Soğuk İçecekler</h3>
          </div>
          <ul class="items">
            <li v-for="(row, i) in menu.icecekler.soguk" :key="'s'+i" class="row">
              <span class="name">{{ row.ad }}</span>
              <span class="price">{{ formatPrice(row.fiyat) }}</span>
            </li>
          </ul>
          <div class="drink-header">
            <span class="drink-icon">🔥</span>
            <h3 class="sub-title">Sıcak İçecekler</h3>
          </div>
          <ul class="items">
            <li v-for="(row, i) in menu.icecekler.sicak" :key="'h'+i" class="row">
              <span class="name">{{ row.ad }}</span>
              <span class="price">{{ formatPrice(row.fiyat) }}</span>
            </li>
          </ul>
        </template>
      </main>
    </template>

    <!-- ─── Footer ─── -->
    <footer class="footer">
      <div class="contact">
        <h3 class="contact-title">İletişim</h3>

        <div class="contact-row">
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24"
            fill="none" stroke="currentColor" stroke-width="2"
            stroke-linecap="round" stroke-linejoin="round" class="contact-icon">
            <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/>
            <circle cx="12" cy="9" r="2.5"/>
          </svg>
          <span>Merkez, Muallim Ali Osman Turan Cd. 33/2, 61420 Çarşıbaşı/Trabzon</span>
        </div>

        <a class="contact-row contact-link" href="tel:+905422659979">
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24"
            fill="none" stroke="currentColor" stroke-width="2"
            stroke-linecap="round" stroke-linejoin="round" class="contact-icon">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.79 19.79 0 0 1 2.12 4.18 2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/>
          </svg>
          <span>0542 265 99 79</span>
        </a>
      </div>

      <a class="maps-btn" :href="MAPS_URL" target="_blank" rel="noopener noreferrer">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24"
          fill="none" stroke="currentColor" stroke-width="2.5"
          stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/>
          <circle cx="12" cy="9" r="2.5"/>
        </svg>
        Konum — Google Haritalar
      </a>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@500;600;700;800&display=swap');

:root {
  --cream: #f9f7f2;
  --burgundy: #6b1c2e;
  --ink: #1a1a1a;
  --line: rgba(26, 26, 26, 0.1);
  --card-radius: 14px;
}

*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  font-family: 'Montserrat', system-ui, sans-serif;
  background: var(--cream);
  color: var(--ink);
  -webkit-font-smoothing: antialiased;
}
</style>

<style scoped>
.page {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
  background: var(--cream);
}

/* ── Logo ── */
.header { padding: 0; }

.logo {
  width: 100%;
  max-width: 100%;
  height: auto;
  display: block;
}

/* ═══════════════════════════
   HOME – Category Grid
   ═══════════════════════════ */
.grid-title {
  margin: 1.2rem 1rem 0.6rem;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--ink);
  opacity: 0.55;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.7rem;
  padding: 0 0.85rem 1.5rem;
}

.cat-card {
  position: relative;
  border: none;
  padding: 0;
  cursor: pointer;
  border-radius: var(--card-radius);
  overflow: hidden;
  aspect-ratio: 1 / 1;
  box-shadow: 0 2px 12px rgba(0,0,0,0.12);
}

.cat-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.35s ease;
}

.cat-card:active .cat-img {
  transform: scale(1.04);
}

.cat-label {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding-bottom: 0.85rem;
  font-size: 0.92rem;
  font-weight: 700;
  color: #fff;
  text-shadow: 0 1px 8px rgba(0,0,0,0.6);
  background: linear-gradient(to top, rgba(0,0,0,0.55) 0%, transparent 55%);
}

/* ═══════════════════════════
   DETAIL – Item List
   ═══════════════════════════ */
.detail-header {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.85rem 0.85rem 0;
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--cream);
}

.back-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border: 1px solid var(--line);
  border-radius: 50%;
  background: #fff;
  cursor: pointer;
  color: var(--ink);
  flex-shrink: 0;
}

.detail-title {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--ink);
}

.main {
  flex: 1;
  padding: 0.75rem 0.85rem 1.5rem;
  max-width: 32rem;
  width: 100%;
  margin: 0 auto;
}

/* ── Item list ── */
.items {
  list-style: none;
  margin: 0;
  padding: 0;
}

.row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.7rem 0;
  border-bottom: 1px solid var(--line);
  font-size: 0.92rem;
  line-height: 1.4;
}

.row:last-child { border-bottom: none; }

.name {
  font-weight: 500;
  flex: 1;
  min-width: 0;
}

.price {
  font-weight: 700;
  color: var(--burgundy);
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}

/* ── İçecek alt başlık ── */
.drink-header {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  margin: 1.1rem 0 0.5rem;
}

.drink-icon { font-size: 1rem; }

.sub-title {
  margin: 0;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  opacity: 0.5;
}

/* ── Footer ── */
.footer {
  margin-top: auto;
  padding: 0.75rem 0.85rem 2.5rem;
  max-width: 32rem;
  width: 100%;
  margin-left: auto;
  margin-right: auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact {
  background: #fff;
  border-radius: 12px;
  padding: 1rem;
  box-shadow: 0 1px 6px rgba(0,0,0,0.07);
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
}

.contact-title {
  margin: 0;
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--burgundy);
}

.contact-row {
  display: flex;
  align-items: flex-start;
  gap: 0.55rem;
  font-size: 0.82rem;
  line-height: 1.45;
  color: var(--ink);
}

.contact-link {
  text-decoration: none;
  color: var(--ink);
  font-weight: 600;
}

.contact-icon {
  flex-shrink: 0;
  margin-top: 0.15rem;
  color: var(--burgundy);
}

.maps-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  width: 100%;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.88rem;
  letter-spacing: 0.04em;
  color: #fff;
  background: var(--burgundy);
  padding: 0.95rem 1rem;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(107, 28, 46, 0.28);
}

.maps-btn:active {
  opacity: 0.88;
  transform: scale(0.99);
}
</style>
