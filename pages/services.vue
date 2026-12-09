<script setup lang="ts">
const { content } = useSiteLanguage()
const page = computed(() => content.value.services)
useSeoMeta({ title: () => page.value.title, description: () => page.value.description })
useHead({ link: [{ rel: 'canonical', href: 'https://mitranetwork.id/services' }] })
</script>

<template>
  <SiteHeader />
  <main>
    <section class="page-hero"><div class="container"><div class="eyebrow">{{ page.eyebrow }}</div><h1>{{ page.h1 }}</h1><p>{{ page.lead }}</p></div></section>
    <section class="section"><div class="container"><div class="cards"><article v-for="(service, index) in page.items" :key="service[0]" class="card"><div class="icon">{{ ['☁','◫','⌘','▣','◈','▤','⌁'][index] }}</div><h3>{{ service[0] }}</h3><p>{{ service[1] }}</p><NuxtLink class="text-link" to="/contact">{{ page.discuss }}</NuxtLink></article></div></div></section>
    <section class="section soft"><div class="container"><div class="cta"><div><h2>{{ page.ctaTitle }}</h2><p>{{ page.ctaText }}</p></div><NuxtLink class="btn white" to="/contact">{{ page.ctaButton }}</NuxtLink></div></div></section>
  </main>
  <SiteFooter />
</template>
