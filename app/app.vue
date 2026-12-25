<template>
  <div class="min-h-screen flex flex-col bg-white text-emerald-950">
    <Navbar />
    <main class="flex-1">
      <NuxtPage />
    </main>
    <FooterSection />
    <WhatsAppFloat />
  </div>
</template>

<script setup lang="ts">
import { onMounted, watch, nextTick } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

const initScrollReveal = () => {
  if (typeof window === 'undefined') return
  const sections = document.querySelectorAll('main section:not(#hero)')
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('reveal-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.08, rootMargin: '0px 0px -30px 0px' }
  )

  sections.forEach((sec) => {
    sec.classList.add('reveal-section')
    observer.observe(sec)
  })
}

onMounted(() => {
  initScrollReveal()
})

watch(
  () => route.fullPath,
  async () => {
    await nextTick()
    setTimeout(initScrollReveal, 80)
  }
)
</script>
