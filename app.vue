<template>
  <NuxtPage />
</template>

<script setup lang="ts">
const { language } = useSiteLanguage()
useHead({ htmlAttrs: { lang: computed(() => language.value) } })
</script>
