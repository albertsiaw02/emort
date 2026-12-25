<template>
  <div>
    <HeroSlider
      title="News & Events"
      subtitle="Stay up to date with admissions announcements, cultural celebrations, and campus highlights at Emort."
      :custom-slides="newsSlides"
    />

    <!-- Featured Story -->
    <section class="py-16 sm:py-20 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center bg-white rounded-3xl overflow-hidden border border-emerald-950/10 shadow-xs">
          <div class="lg:col-span-6 h-72 lg:h-full bg-emerald-900">
            <img :src="nSlide1" alt="2026/2027 Admissions Now Open" class="w-full h-full object-cover" />
          </div>
          <div class="lg:col-span-6 p-7 sm:p-10 space-y-4">
            <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">Featured • September 2026</span>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950">
              2026/2027 Admissions Now Open
            </h2>
            <p class="text-sm sm:text-base text-emerald-950/75 leading-relaxed">
              Enrollment is open for Preschool and Basic School at Emort School Complex in Ashaley Botwe. Book a campus tour to meet our teachers, explore our multilingual classrooms, and reserve your child’s place.
            </p>
            <NuxtLink
              to="/admissions"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-emerald-950 text-white text-sm font-semibold hover:bg-emerald-900 transition-colors"
            >
              View Admission Details
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- All Announcements Grid -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-10">
          Recent Updates
        </h2>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-7">
          <article
            v-for="item in articles"
            :key="item.headline"
            class="flex flex-col rounded-3xl overflow-hidden border border-emerald-950/10 bg-white shadow-2xs"
          >
            <div class="aspect-[4/3] overflow-hidden bg-emerald-900">
              <img :src="item.image" :alt="item.headline" class="w-full h-full object-cover" />
            </div>
            <div class="p-6 flex-1 flex flex-col">
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">{{ item.date }}</span>
              <h3 class="text-lg font-bold text-emerald-950 mt-1.5 mb-2">{{ item.headline }}</h3>
              <p class="text-sm text-emerald-950/75 leading-relaxed">{{ item.summary }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import nSlide1 from '~/assets/images/Graduation2-700x660.jpg'
import nSlide2 from '~/assets/images/IMG-20231020-WA0005.jpg'
import nSlide3 from '~/assets/images/IMG-20231020-WA0007.jpg'
import nSlide4 from '~/assets/images/IMG-20231020-WA0013.jpg'

const newsSlides = [
  { image: nSlide1, alt: 'Graduation ceremony at Emort' },
  { image: nSlide2, alt: 'Cultural day celebration' },
  { image: nSlide3, alt: 'School sports and events' },
]

const articles = [
  {
    date: 'August 2026',
    headline: 'Annual Graduation & Cultural Day',
    summary:
      'Families gathered to celebrate our graduating learners with French and Russian recitations, music, and awards.',
    image: nSlide2,
  },
  {
    date: 'July 2026',
    headline: 'Inter-House Sports & Wellness Week',
    summary:
      'Students showcased teamwork, sportsmanship, and energy across track events, football, and creative relay games.',
    image: nSlide3,
  },
  {
    date: 'June 2026',
    headline: 'Russian Language Lecturers Visit Emort',
    summary:
      'University of Ghana and Yaroslavl State Pedagogical University lecturers visited to encourage our young Russian learners.',
    image: nSlide4,
  },
]
</script>
