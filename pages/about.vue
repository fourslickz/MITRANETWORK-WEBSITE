<script setup lang="ts">
const { content } = useSiteLanguage()
const page = computed(() => content.value.about)
useSeoMeta({ title: () => page.value.title, description: () => page.value.description })
useHead({ link: [{ rel: 'canonical', href: 'https://mitranetwork.id/about' }] })
</script>

<template>
  <SiteHeader />
  <main>
    <section class="page-hero"><div class="container"><div class="eyebrow">{{ page.eyebrow }}</div><h1>{{ page.h1 }}</h1><p>{{ page.lead }}</p></div></section>
    <section class="section"><div class="container split"><div><h2>{{ page.heading }}</h2><p>{{ page.p1 }}</p><p>{{ page.p2 }}</p></div><div class="panel"><div class="eyebrow">{{ page.principles }}</div><template v-for="principle in page.items" :key="principle[0]"><h3>{{ principle[0] }}</h3><p>{{ principle[1] }}</p></template></div></div></section>
  </main>
  <SiteFooter />
</template>
