<template>
  <section id="news" class="py-16 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
          News &amp; Events
        </h2>
        <a
          href="https://emortschoolcomplex.com/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 text-sm font-bold text-emerald-800 hover:text-emerald-950 transition-colors"
        >
          <span>All news</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
          </svg>
        </a>
      </div>

      <!-- 3 Cards matching UI reference with green border, cutout notches & text underneath -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-7">
        <article
          v-for="item in newsItems"
          :key="item.headline"
          class="group flex flex-col"
        >
          <!-- Image with top-right & bottom-right cutout notches -->
          <div class="relative rounded-3xl overflow-hidden aspect-[4/3] bg-emerald-900">
            <img
              :src="item.image"
              :alt="item.headline"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />

            <!-- Top-right cutout notch with category & date pills -->
            <div class="absolute top-0 right-0 bg-white pl-3 pb-2.5 pt-1 pr-1 rounded-bl-2xl flex items-center gap-1.5">
              <span class="px-2.5 py-1 rounded-full bg-[#f2f4f0] text-emerald-950 text-[11px] font-semibold">
                {{ item.category }}
              </span>
              <span class="px-2.5 py-1 rounded-full bg-[#f2f4f0] text-emerald-950 text-[11px] font-semibold">
                {{ item.date }}
              </span>
            </div>

            <!-- Bottom-right cutout notch with circular arrow button -->
            <div class="absolute bottom-0 right-0 bg-white pt-2.5 pl-2.5 rounded-tl-2xl">
              <a
                href="https://emortschoolcomplex.com/"
                target="_blank"
                rel="noopener noreferrer"
                :aria-label="`Read ${item.headline}`"
                class="w-10 h-10 rounded-full bg-emerald-950 group-hover:bg-lime-400 text-white group-hover:text-emerald-950 flex items-center justify-center transition-colors"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                </svg>
              </a>
            </div>
          </div>

          <!-- Text underneath the image -->
          <div class="pt-4">
            <h3 class="text-lg font-bold text-emerald-950 group-hover:text-emerald-700 transition-colors leading-snug">
              {{ item.headline }}
            </h3>
            <p class="text-sm text-emerald-950/70 line-clamp-2 mt-1.5 leading-relaxed">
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
    category: 'Admissions',
    date: 'Sept 2026',
    headline: '2026/2027 Admissions Now Open',
    summary:
      'Enrollment is open for Preschool and Basic School. Book a campus tour to meet our teachers and reserve your child’s place.',
    image: news1,
  },
  {
    category: 'Events',
    date: 'Aug 2026',
    headline: 'Annual Graduation & Cultural Day',
    summary:
      'Families gathered to celebrate our graduating learners with French and Russian recitations, music, and awards.',
    image: news2,
  },
  {
    category: 'Sports',
    date: 'July 2026',
    headline: 'Inter-House Sports & Wellness Week',
    summary:
      'Students showcased teamwork, sportsmanship, and energy across track events, football, and creative relay games.',
    image: news3,
  },
]
</script>
