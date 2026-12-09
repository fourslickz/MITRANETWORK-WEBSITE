<script setup lang="ts">
const { content } = useSiteLanguage()
const page = computed(() => content.value.pricing)
useSeoMeta({ title: () => page.value.title, description: () => page.value.description })
useHead({ link: [{ rel: 'canonical', href: 'https://mitranetwork.id/pricing' }] })
</script>

<template>
  <SiteHeader />
  <main>
    <section class="page-hero"><div class="container"><div class="eyebrow">{{ page.eyebrow }}</div><h1>{{ page.h1 }}</h1><p>{{ page.lead }}</p></div></section>
    <section class="section"><div class="container"><div class="cards pricing-cards"><article v-for="item in page.items" :key="item.name" class="card pricing-card"><h2>{{ item.name }}</h2><p>{{ item.description }}</p><div class="price-caption">{{ page.price }}</div><div class="price-label">{{ item.amount }}</div><p class="price-basis">{{ item.basis }}</p><h3 class="scope-title">{{ page.includes }}</h3><ul class="checklist"><li v-for="scope in item.includes" :key="scope">{{ scope }}</li></ul><NuxtLink class="btn" to="/contact">{{ page.request }}</NuxtLink></article></div></div></section>
    <section class="section soft"><div class="container pricing-note"><div class="eyebrow">{{ page.noteTitle }}</div><p>{{ page.note }}</p></div></section>
  </main>
  <SiteFooter />
</template>
