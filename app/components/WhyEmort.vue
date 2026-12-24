<template>
  <section id="why-emort" class="py-16 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-12">
        <div class="lg:col-span-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-4">
            Why Parents Choose Emort
          </h2>
          <p class="text-base text-emerald-950/75 leading-relaxed">
            Built on care, multilingual excellence, and strong moral values, we give every child a confident start in a safe and welcoming environment.
          </p>
        </div>
        <div class="lg:col-span-6">
          <div class="rounded-3xl overflow-hidden aspect-[16/9] bg-emerald-900 shadow-md">
            <img
              :src="whyImg"
              alt="Students thriving at Emort School Complex"
              class="w-full h-full object-cover object-center"
            />
          </div>
        </div>
      </div>

      <!-- 4 cards in a row, stacking on phones, with SVG icons -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="item in reasons"
          :key="item.title"
          class="p-6 rounded-2xl bg-white border border-emerald-950/10 hover:border-lime-400 hover:shadow-md transition-all"
        >
          <div class="w-12 h-12 rounded-xl bg-lime-400/25 text-emerald-900 flex items-center justify-center mb-4">
            <svg v-if="item.icon === 'globe'" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9" />
            </svg>
            <svg v-else-if="item.icon === 'heart'" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
            </svg>
            <svg v-else-if="item.icon === 'shield'" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
            <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
          </div>
          <h3 class="text-lg font-bold text-emerald-950 mb-2">{{ item.title }}</h3>
          <p class="text-sm text-emerald-950/75 leading-relaxed">{{ item.sentence }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import whyImg from '~/assets/images/IMG-20231005-WA0027.jpg'

const reasons = [
  {
    icon: 'globe',
    title: 'French and Russian',
    sentence: 'Early bilingual and multilingual exposure opens global doors and sharpens young minds.',
  },
  {
    icon: 'heart',
    title: 'Faith-Based Values',
    sentence: 'We instill honesty, respect, kindness, and strong moral character in daily school life.',
  },
  {
    icon: 'shield',
    title: 'Safe Preschool',
    sentence: 'A secure, gated campus with attentive supervision gives every parent complete peace of mind.',
  },
  {
    icon: 'users',
    title: 'Caring Teachers',
    sentence: 'Passionate educators nurture each child’s confidence, curiosity, and individual pace.',
  },
]
</script>
