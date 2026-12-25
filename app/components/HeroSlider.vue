<template>
  <section id="hero" class="relative min-h-screen flex items-center justify-center overflow-hidden bg-emerald-950">
    <!-- Smooth Sliding Background Track (no blinking) -->
    <div
      class="absolute inset-0 flex transition-transform duration-1000 ease-in-out"
      :style="{ transform: `translateX(-${currentSlide * 100}%)` }"
    >
      <div
        v-for="(slide, idx) in slides"
        :key="idx"
        class="w-full h-full shrink-0 relative"
      >
        <img
          :src="slide.image"
          :alt="slide.alt"
          class="w-full h-full object-cover object-center"
        />
      </div>
    </div>

    <!-- Static Dark Overlay -->
    <div class="absolute inset-0 bg-gradient-to-b from-emerald-950/70 via-emerald-950/50 to-emerald-950/85 z-0 pointer-events-none" />

    <!-- Static Hero Center Content (does not move when slides change) -->
    <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 pt-20 pb-28 sm:pb-24 text-center text-white">
      <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight mb-5">
        {{ title }}
      </h1>

      <p class="max-w-2xl mx-auto text-base sm:text-lg text-white/90 leading-relaxed mb-8">
        {{ subtitle }}
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-3.5">
        <NuxtLink
          to="/admissions"
          class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-lime-400 hover:bg-lime-300 text-emerald-950 font-bold text-sm sm:text-base transition-all shadow-lg shadow-lime-400/20"
        >
          <span>Apply for 2026/2027</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </NuxtLink>
        <NuxtLink
          to="/about"
          class="w-full sm:w-auto inline-flex items-center justify-center px-7 py-3.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-md border border-white/25 text-white font-semibold text-sm sm:text-base transition-all"
        >
          Explore Our School
        </NuxtLink>
      </div>

    
    </div>

    <!-- Floating Card: Bottom Left Corner -->
    <div class="hidden md:flex items-center gap-3.5 p-4 rounded-2xl bg-white/15 backdrop-blur-md border border-white/20 text-white max-w-sm absolute bottom-6 left-6 z-10 shadow-lg">
      <img
        :src="thumbImg"
        alt="Students learning"
        class="w-14 h-14 rounded-xl object-cover shrink-0"
      />
      <div>
        <p class="text-sm font-bold text-white">Multilingual Foundation</p>
        <p class="text-xs text-white/85 leading-snug mt-1">
          English, French &amp; Russian taught from early years in a nurturing, interactive setting.
        </p>
      </div>
    </div>

    <!-- Floating Card: Bottom Right Corner -->
    <div class="hidden md:flex items-center justify-between gap-3.5 p-4 rounded-2xl bg-white/15 backdrop-blur-md border border-white/20 text-white max-w-sm absolute bottom-6 right-6 z-10 shadow-lg">
      <div>
        <p class="text-sm font-bold text-white">Preschool &amp; Basic School</p>
        <p class="text-xs text-white/85 leading-snug mt-1">
          Ashaley Botwe – Adenta, Accra. Safe, faith-based learning for ages 18 months to Basic 6.
        </p>
      </div>
      <span class="shrink-0 w-8 h-8 rounded-full bg-lime-400 text-emerald-950 flex items-center justify-center font-bold text-sm">
        +
      </span>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import slide1Img from '~/assets/images/IMG-20231005-WA0018.jpg'
import slide2Img from '~/assets/images/IMG-20231005-WA0021.jpg'
import slide3Img from '~/assets/images/Graduation2-700x660.jpg'
import thumbImg from '~/assets/images/IMG-20231005-WA0027-300x200.jpg'

const props = withDefaults(
  defineProps<{
    title?: string
    subtitle?: string
    customSlides?: { image: string; alt: string }[]
  }>(),
  {
    title: 'Welcome to Emort School Complex',
    subtitle:
      'A supportive home where children flourish academically, socially, and emotionally—guided by faith-based values, caring teachers, and French & Russian language excellence.',
    customSlides: undefined,
  }
)

const defaultSlides = [
  { image: slide1Img, alt: 'Emort School Complex campus' },
  { image: slide2Img, alt: 'Students in classroom' },
  { image: slide3Img, alt: 'Graduation celebration at Emort' },
]

const slides = props.customSlides && props.customSlides.length > 0 ? props.customSlides : defaultSlides

const currentSlide = ref(0)
let timer: ReturnType<typeof setInterval> | null = null

const goToSlide = (idx: number) => {
  currentSlide.value = idx
}

onMounted(() => {
  timer = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.length
  }, 5500)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>
