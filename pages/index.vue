<script setup lang="ts">
const { content } = useSiteLanguage()
const page = computed(() => content.value.home)
useSeoMeta({
  title: () => page.value.title,
  description: () => page.value.description,
  ogTitle: () => page.value.ogTitle,
  ogDescription: () => page.value.ogDescription,
  ogType: 'website'
})
useHead({ link: [{ rel: 'canonical', href: 'https://mitranetwork.id/' }] })
</script>

<template>
  <SiteHeader />
  <main>
    <section class="hero"><div class="container hero-grid"><div>
      <div class="eyebrow">{{ page.eyebrow }}</div>
      <h1>{{ page.h1a }} <em>{{ page.h1b }}</em></h1>
      <p class="hero-copy">{{ page.lead }}</p>
      <div class="actions"><NuxtLink class="btn" to="/contact">{{ page.discuss }}</NuxtLink><NuxtLink class="btn outline" to="/services">{{ page.explore }}</NuxtLink></div>
      <div class="proof"><div v-for="item in page.proof" :key="item[0]"><strong>{{ item[0] }}</strong><span>{{ item[1] }}</span></div></div>
    </div>
    <div class="visual"><div class="visual-head"><span>{{ page.dashboard[0] }}</span><span class="status">{{ page.dashboard[1] }}</span></div><div class="visual-title">{{ page.dashboard[2] }}</div><div class="metric-grid"><div class="metric"><small>{{ page.dashboard[3] }}</small><b>{{ page.dashboard[4] }}</b></div><div class="metric"><small>{{ page.dashboard[5] }}</small><b>{{ page.dashboard[6] }}</b></div><div class="metric"><small>{{ page.dashboard[7] }}</small><b>{{ page.dashboard[8] }}</b></div><div class="metric"><small>{{ page.dashboard[9] }}</small><b>{{ page.dashboard[10] }}</b></div></div><div class="chart"><i style="height:34%"></i><i style="height:48%"></i><i style="height:43%"></i><i style="height:68%"></i><i style="height:58%"></i><i style="height:82%"></i><i style="height:74%"></i><i style="height:96%"></i><i style="height:86%"></i><i style="height:100%"></i></div></div></div></section>
    <section class="section"><div class="container"><div class="section-head center"><div class="eyebrow">{{ page.what }}</div><h2>{{ page.servicesTitle }}</h2><p>{{ page.servicesLead }}</p></div><div class="cards"><article v-for="(card, index) in page.cards" :key="card[0]" class="card"><div class="icon">{{ ['☁','⌘','◈','◎','▤','⌁'][index] }}</div><h3>{{ card[0] }}</h3><p>{{ card[1] }}</p><NuxtLink class="text-link" to="/services">{{ page.exploreService }}</NuxtLink></article></div></div></section>
    <section class="section soft"><div class="container split"><div><div class="eyebrow">{{ page.partner }}</div><h2>{{ page.simplify }}</h2><p>{{ page.partnerText }}</p><ul class="checklist"><li v-for="item in page.checklist" :key="item">{{ item }}</li></ul><NuxtLink class="btn" to="/about">{{ page.aboutLink }}</NuxtLink></div><div class="panel"><div class="big">{{ page.build }}</div><h3>{{ page.modernize }}</h3><p>{{ page.buildText }}</p><div style="height:1px;background:#d2e1ec;margin:25px 0"></div><div class="big">{{ page.operate }}</div><h3>{{ page.improve }}</h3><p>{{ page.operateText }}</p></div></div></section>
    <section class="section"><div class="container"><div class="section-head center"><div class="eyebrow">{{ page.process }}</div><h2>{{ page.progressTitle }}</h2><p>{{ page.progressLead }}</p></div><div class="steps"><div v-for="step in page.steps" :key="step[0]" class="step"><b>{{ step[0] }}</b><h3>{{ step[1] }}</h3><p>{{ step[2] }}</p></div></div></div></section>
    <section class="section soft"><div class="container"><div class="cta"><div><div class="eyebrow" style="color:#8bc8f0">{{ page.ctaEyebrow }}</div><h2>{{ page.ctaTitle }}</h2><p>{{ page.ctaText }}</p></div><NuxtLink class="btn white" to="/contact">{{ page.ctaButton }}</NuxtLink></div></div></section>
  </main>
  <SiteFooter />
</template>
