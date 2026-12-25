<template>
  <header
    :class="[
      'fixed top-0 left-0 right-0 z-50 transition-all duration-300',
      scrolled
        ? 'bg-white/95 backdrop-blur-md shadow-sm border-b border-emerald-950/10 py-3'
        : 'bg-gradient-to-b from-black/55 to-transparent py-4',
    ]"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between gap-4">
      <!-- Logo -->
      <NuxtLink to="/" class="flex items-center gap-2.5 shrink-0">
        <div
          :class="[
            'rounded-xl px-2.5 py-1 transition-colors',
            scrolled ? 'bg-emerald-950' : 'bg-transparent',
          ]"
        >
          <img
            :src="logoImg"
            alt="Emort School Complex"
            class="h-8 sm:h-9 w-auto object-contain"
          />
        </div>
      </NuxtLink>

      <!-- Desktop Nav -->
      <nav class="hidden lg:flex items-center gap-7 text-sm font-medium">
        <NuxtLink
          to="/"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          Home
        </NuxtLink>
        <NuxtLink
          to="/about"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          About
        </NuxtLink>

        <!-- Academic Dropdown -->
        <div class="relative group">
          <button
            type="button"
            :class="[
              'inline-flex items-center gap-1 transition-colors hover:text-lime-500 py-1',
              scrolled ? 'text-emerald-950/80' : 'text-white/90',
            ]"
          >
            <span>Academic</span>
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          <div class="invisible opacity-0 group-hover:visible group-hover:opacity-100 transition-all duration-200 absolute left-0 top-full pt-2 w-44">
            <div class="bg-white rounded-xl shadow-lg border border-emerald-950/10 py-1.5 text-emerald-950">
              <NuxtLink
                to="/academics"
                class="block px-4 py-2 text-sm font-medium hover:bg-emerald-50 hover:text-emerald-800"
              >
                Overview
              </NuxtLink>
              <NuxtLink
                to="/french"
                class="block px-4 py-2 text-sm font-medium hover:bg-emerald-50 hover:text-emerald-800"
              >
                French
              </NuxtLink>
              <NuxtLink
                to="/russian"
                class="block px-4 py-2 text-sm font-medium hover:bg-emerald-50 hover:text-emerald-800"
              >
                Russian
              </NuxtLink>
            </div>
          </div>
        </div>

        <NuxtLink
          to="/admissions"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          Admissions
        </NuxtLink>
        <NuxtLink
          to="/staff"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          Team
        </NuxtLink>
        <NuxtLink
          to="/gallery"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          Gallery
        </NuxtLink>
        <NuxtLink
          to="/news"
          :class="['transition-colors hover:text-lime-500', scrolled ? 'text-emerald-950/80' : 'text-white/90']"
        >
          News
        </NuxtLink>
      </nav>

      <!-- Desktop CTAs -->
      <div class="hidden lg:flex items-center gap-3 shrink-0">
        <NuxtLink
          to="/contact"
          :class="[
            'px-4 py-2 rounded-full text-sm font-semibold transition-all',
            scrolled
              ? 'bg-emerald-950 text-white hover:bg-emerald-900'
              : 'bg-white text-emerald-950 hover:bg-lime-100',
          ]"
        >
          Visit Us
        </NuxtLink>
        <NuxtLink
          to="/admissions"
          :class="[
            'px-4 py-2 rounded-full text-sm font-semibold border transition-all',
            scrolled
              ? 'border-emerald-950/25 text-emerald-950 hover:bg-emerald-50'
              : 'border-white/50 text-white hover:bg-white/15',
          ]"
        >
          Apply Now
        </NuxtLink>
      </div>

      <!-- Mobile Menu Button -->
      <button
        type="button"
        @click="mobileOpen = !mobileOpen"
        aria-label="Toggle navigation menu"
        :class="[
          'lg:hidden p-2 rounded-lg transition-colors',
          scrolled ? 'text-emerald-950 hover:bg-emerald-50' : 'text-white hover:bg-white/15',
        ]"
      >
        <svg v-if="!mobileOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Drawer -->
    <div
      v-if="mobileOpen"
      class="lg:hidden bg-white border-t border-emerald-950/10 shadow-lg px-4 py-5 space-y-2"
    >
      <NuxtLink to="/" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        Home
      </NuxtLink>
      <NuxtLink to="/about" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        About
      </NuxtLink>
      <div class="py-1">
        <p class="py-1.5 text-base font-medium text-emerald-950">Academic</p>
        <div class="pl-4 space-y-1 border-l-2 border-emerald-950/15">
          <NuxtLink to="/french" @click="mobileOpen = false" class="block py-1.5 text-sm font-medium text-emerald-950/80 hover:text-emerald-700">
            French
          </NuxtLink>
          <NuxtLink to="/russian" @click="mobileOpen = false" class="block py-1.5 text-sm font-medium text-emerald-950/80 hover:text-emerald-700">
            Russian
          </NuxtLink>
        </div>
      </div>
      <NuxtLink to="/#how-to-apply" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        Admissions
      </NuxtLink>
      <NuxtLink to="/#team" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        Team
      </NuxtLink>
      <NuxtLink to="/gallery" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        Gallery
      </NuxtLink>
      <NuxtLink to="/#faq" @click="mobileOpen = false" class="block py-2 text-base font-medium text-emerald-950 hover:text-emerald-700">
        FAQ
      </NuxtLink>
      <div class="pt-3 flex flex-col sm:flex-row gap-2.5 border-t border-emerald-950/10">
        <a
          href="#visit-us"
          @click="mobileOpen = false"
          class="w-full text-center px-4 py-2.5 rounded-full text-sm font-semibold bg-emerald-950 text-white"
        >
          Book a Visit
        </a>
        <a
          href="#how-to-apply"
          @click="mobileOpen = false"
          class="w-full text-center px-4 py-2.5 rounded-full text-sm font-semibold bg-lime-400 text-emerald-950"
        >
          Apply Now
        </a>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import logoImg from '~/assets/images/Emort-New-Logo-White-With-Background.png'

const scrolled = ref(false)
const mobileOpen = ref(false)

const onScroll = () => {
  scrolled.value = window.scrollY > 40
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>
