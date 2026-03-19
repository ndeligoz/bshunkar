<script setup>
import menu from './data/menu.json'

const MAPS_URL = 'https://share.google/YlNNNRb2i6KTTBBHI'

function formatPrice(n) {
  return new Intl.NumberFormat('tr-TR').format(n) + ' ₺'
}
</script>

<template>
  <div class="page">
    <header class="header">
      <img
        class="logo"
        src="/logo.png"
        width="280"
        height="auto"
        alt="Hünkar Restoran"
      />
    </header>

    <main class="main">
      <section class="section">
        <h2 class="section-title">Kahvaltı</h2>
        <ul class="items">
          <li v-for="(row, i) in menu.kahvalti" :key="'k' + i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>
      </section>

      <section class="section">
        <h2 class="section-title">Ana yemekler</h2>
        <ul class="items">
          <li v-for="(row, i) in menu.ana_yemekler" :key="'a' + i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>
      </section>

      <section class="section">
        <h2 class="section-title">Salatalar</h2>
        <ul class="items">
          <li v-for="(row, i) in menu.salatalar" :key="'s' + i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>
      </section>

      <section class="section">
        <h2 class="section-title">İçecekler</h2>
        <h3 class="sub-title">Soğuk</h3>
        <ul class="items">
          <li v-for="(row, i) in menu.icecekler.soguk" :key="'is' + i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>
        <h3 class="sub-title">Sıcak</h3>
        <ul class="items">
          <li v-for="(row, i) in menu.icecekler.sicak" :key="'ih' + i" class="row">
            <span class="name">{{ row.ad }}</span>
            <span class="price">{{ formatPrice(row.fiyat) }}</span>
          </li>
        </ul>
      </section>
    </main>

    <footer class="footer">
      <a
        class="maps-btn"
        :href="MAPS_URL"
        target="_blank"
        rel="noopener noreferrer"
      >
        Konum — Google Haritalar
      </a>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@500;600;700&display=swap');

:root {
  --cream: #f9f7f2;
  --burgundy: #6b1c2e;
  --ink: #1a1a1a;
  --line: rgba(26, 26, 26, 0.12);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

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
  background: var(--cream);
  background-image: radial-gradient(
    ellipse 120% 80% at 50% -20%,
    rgba(107, 28, 46, 0.04),
    transparent 55%
  );
}

.header {
  padding: 1.25rem 1rem 0.5rem;
  text-align: center;
}

.logo {
  max-width: min(72vw, 280px);
  height: auto;
  display: block;
  margin: 0 auto;
}

.main {
  padding: 0 1.1rem 1.5rem;
  max-width: 32rem;
  margin: 0 auto;
}

.section {
  margin-top: 1.35rem;
}

.section-title {
  margin: 0 0 0.65rem;
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--burgundy);
  border-bottom: 1px solid var(--line);
  padding-bottom: 0.45rem;
}

.sub-title {
  margin: 1rem 0 0.5rem;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  opacity: 0.75;
}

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
  padding: 0.55rem 0;
  border-bottom: 1px solid var(--line);
  font-size: 0.92rem;
  line-height: 1.35;
}

.row:last-child {
  border-bottom: none;
}

.name {
  font-weight: 500;
  flex: 1;
  min-width: 0;
}

.price {
  font-weight: 600;
  color: var(--burgundy);
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}

.footer {
  padding: 0 1.1rem 2rem;
  max-width: 32rem;
  margin: 0 auto;
}

.maps-btn {
  display: block;
  width: 100%;
  text-align: center;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.88rem;
  letter-spacing: 0.04em;
  color: #fff;
  background: var(--burgundy);
  padding: 0.95rem 1rem;
  border-radius: 10px;
  box-shadow: 0 2px 12px rgba(107, 28, 46, 0.22);
}

.maps-btn:active {
  opacity: 0.92;
  transform: scale(0.99);
}
</style>
