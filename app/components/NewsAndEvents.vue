<template>
  <section id="news" class="py-16 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-12">
        <div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
            News &amp; Events
          </h2>
        </div>
        <a
          href="/app/pages/about.vue"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 text-sm font-bold text-emerald-900 hover:text-emerald-700 transition-colors"
        >
          <span>All news</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
          </svg>
        </a>
      </div>

      <!-- 3 News Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <article
          v-for="item in newsItems"
          :key="item.headline"
          class="group rounded-2xl overflow-hidden border border-emerald-950/10 bg-white hover:shadow-md transition-all flex flex-col"
        >
          <div class="h-48 overflow-hidden bg-emerald-900">
            <img
              :src="item.image"
              :alt="item.headline"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
          </div>
          <div class="p-5 flex-1 flex flex-col">
            <time class="text-xs font-bold text-emerald-700 uppercase tracking-wider">{{ item.date }}</time>
            <h3 class="text-lg font-bold text-emerald-950 mt-1.5 mb-2 leading-snug">
              {{ item.headline }}
            </h3>
            <p class="text-sm text-emerald-950/75 line-clamp-2">
              {{ item.summary }}
            </p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import news1 from '~/assets/images/Graduation2-700x660.jpg'
import news2 from '~/assets/images/IMG-20231020-WA0005.jpg'
import news3 from '~/assets/images/IMG-20231020-WA0007.jpg'

const newsItems = [
  {
    date: 'September 2026',
    headline: '2026/2027 Admissions Now Open',
    summary:
      'Enrollment is open for Preschool and Basic School. Book a campus tour to meet our teachers and reserve your child’s place.',
    image: news1,
  },
  {
    date: 'August 2026',
    headline: 'Annual Graduation & Cultural Day',
    summary:
      'Families gathered to celebrate our graduating learners with French and Russian recitations, music, and awards.',
    image: news2,
  },
  {
    date: 'July 2026',
    headline: 'Inter-House Sports & Wellness Week',
    summary:
      'Students showcased teamwork, sportsmanship, and energy across track events, football, and creative relay games.',
    image: news3,
  },
]
</script>
