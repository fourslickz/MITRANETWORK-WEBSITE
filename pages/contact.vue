<script setup lang="ts">
const { content, language } = useSiteLanguage()
const page = computed(() => content.value.contact)
useSeoMeta({ title: () => page.value.title, description: () => page.value.description })
useHead({ link: [{ rel: 'canonical', href: 'https://mitranetwork.id/contact' }] })
const form = reactive({ name: '', email: '', company: '', service: '', message: '' })
const mailto = computed(() => {
  const labels = language.value === 'id'
    ? { subject: 'Permintaan proyek — Mitranetwork', name: 'Nama', email: 'Email', company: 'Perusahaan', service: 'Layanan', details: 'Detail proyek' }
    : { subject: 'Project inquiry — Mitranetwork', name: 'Name', email: 'Email', company: 'Company', service: 'Service', details: 'Project details' }
  const body = `${labels.name}: ${form.name}\n${labels.email}: ${form.email}\n${labels.company}: ${form.company}\n${labels.service}: ${form.service}\n\n${labels.details}:\n${form.message}`
  return `mailto:hello@mitranetwork.id?subject=${encodeURIComponent(labels.subject)}&body=${encodeURIComponent(body)}`
})
</script>

<template>
  <SiteHeader />
  <main>
    <section class="page-hero"><div class="container"><div class="eyebrow">{{ page.eyebrow }}</div><h1>{{ page.h1 }}</h1><p>{{ page.lead }}</p></div></section>
    <section class="section"><div class="container split"><div><h2>{{ page.heading }}</h2><p>{{ page.intro }}</p><p><strong>{{ page.email }}</strong><br><a href="mailto:hello@mitranetwork.id" style="color:var(--blue)">hello@mitranetwork.id</a></p><p><strong>{{ page.area }}</strong><br>{{ page.areaValue }}</p></div>
      <form class="form" @submit.prevent="navigateTo(mailto, { external: true })">
        <div class="field"><label for="name">{{ page.name }}</label><input id="name" v-model="form.name" required :placeholder="page.namePlaceholder"></div>
        <div class="field"><label for="email">{{ page.workEmail }}</label><input id="email" v-model="form.email" type="email" required :placeholder="page.emailPlaceholder"></div>
        <div class="field"><label for="company">{{ page.company }}</label><input id="company" v-model="form.company" :placeholder="page.companyPlaceholder"></div>
        <div class="field"><label for="service">{{ page.need }}</label><select id="service" v-model="form.service"><option value="">{{ page.select }}</option><option v-for="option in page.options" :key="option">{{ option }}</option></select></div>
        <div class="field"><label for="message">{{ page.message }}</label><textarea id="message" v-model="form.message" required :placeholder="page.messagePlaceholder"></textarea></div>
        <button class="btn" type="submit">{{ page.submit }}</button><small style="color:var(--muted)">{{ page.note }}</small>
      </form>
    </div></section>
  </main>
  <SiteFooter />
</template>
