<script setup lang="ts">
const menuOpen = ref(false)
const { language, content, setLanguage } = useSiteLanguage()
</script>

<template>
  <div class="topbar">
    <div class="container">
      <span>IT Infrastructure • Cloud • DevOps</span>
      <div class="topbar-tools">
        <span>{{ content.header.tagline }}</span>
        <div class="language-switch" role="group" aria-label="Language / Bahasa">
          <button type="button" :aria-pressed="language === 'id'" @click="setLanguage('id')">ID</button>
          <button type="button" :aria-pressed="language === 'en'" @click="setLanguage('en')">EN</button>
        </div>
      </div>
    </div>
  </div>
  <header class="container nav">
    <NuxtLink to="/" class="brand" @click="menuOpen = false">MITRA<span>NETWORK</span></NuxtLink>
    <button
      class="mobile-toggle"
      type="button"
      :aria-expanded="menuOpen"
      aria-controls="primary-navigation"
      :aria-label="menuOpen ? (language === 'id' ? 'Tutup menu navigasi' : 'Close navigation menu') : (language === 'id' ? 'Buka menu navigasi' : 'Open navigation menu')"
      @click="menuOpen = !menuOpen"
    >
      <span aria-hidden="true">{{ menuOpen ? '×' : '☰' }}</span>
    </button>
    <nav id="primary-navigation" class="navlinks" :class="{ 'is-open': menuOpen }" :aria-label="content.nav.aria">
      <NuxtLink to="/services" @click="menuOpen = false">{{ content.nav.services }}</NuxtLink>
      <NuxtLink to="/pricing" @click="menuOpen = false">{{ content.nav.pricing }}</NuxtLink>
      <NuxtLink to="/about" @click="menuOpen = false">{{ content.nav.about }}</NuxtLink>
      <NuxtLink to="/contact" class="btn" @click="menuOpen = false">{{ content.nav.contact }} ↗</NuxtLink>
    </nav>
  </header>
</template>
