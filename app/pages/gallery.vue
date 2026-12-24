<template>
  <div>
    <HeroSlider
      title="School Gallery"
      subtitle="Explore memorable moments from our classrooms, cultural celebrations, sports days, and graduation ceremonies."
      :custom-slides="gallerySlides"
    />

    <!-- Featured Event Spotlights -->
    <section class="py-16 sm:py-20 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-2">
            Featured School Events
          </h2>
          <p class="text-sm sm:text-base text-emerald-950/75">
            Highlights from our recent celebrations, academic showcases, and community gatherings.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <article
            v-for="event in featuredEvents"
            :key="event.title"
            class="bg-white rounded-3xl overflow-hidden border border-emerald-950/10 shadow-xs flex flex-col"
          >
            <button
              type="button"
              @click="activePhoto = { src: event.image, alt: event.title }"
              class="h-56 overflow-hidden bg-emerald-900 text-left focus:outline-none"
            >
              <img
                :src="event.image"
                :alt="event.title"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
              />
            </button>
            <div class="p-6 flex-1 flex flex-col">
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-700">{{ event.date }}</span>
              <h3 class="text-lg font-bold text-emerald-950 mt-1 mb-2">{{ event.title }}</h3>
              <p class="text-sm text-emerald-950/75 leading-relaxed">{{ event.description }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- All School Images Grid -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-10">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-2">
            All School Photos
          </h2>
          <p class="text-sm sm:text-base text-emerald-950/75">
            Tap any photo to view it in full size.
          </p>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4">
          <button
            v-for="(photo, idx) in allPhotos"
            :key="idx"
            type="button"
            @click="activePhoto = photo"
            class="group relative rounded-2xl overflow-hidden aspect-[4/3] bg-emerald-900 focus:outline-none focus:ring-2 focus:ring-lime-400"
          >
            <img
              :src="photo.src"
              :alt="photo.alt"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition-colors flex items-end p-3">
              <span class="opacity-0 group-hover:opacity-100 text-xs font-semibold text-white bg-black/60 px-2.5 py-1 rounded-full transition-opacity">
                View
              </span>
            </div>
          </button>
        </div>
      </div>
    </section>

    <!-- Lightbox Modal -->
    <div
      v-if="activePhoto"
      @click="activePhoto = null"
      class="fixed inset-0 z-50 bg-black/85 backdrop-blur-xs flex items-center justify-center p-4"
    >
      <div @click.stop class="relative max-w-4xl w-full">
        <button
          type="button"
          @click="activePhoto = null"
          aria-label="Close image"
          class="absolute -top-10 right-0 text-white hover:text-lime-400 text-sm font-bold"
        >
          Close ✕
        </button>
        <img
          :src="activePhoto.src"
          :alt="activePhoto.alt"
          class="w-full max-h-[82vh] object-contain rounded-2xl"
        />
        <p class="text-center text-white/85 text-sm mt-3">{{ activePhoto.alt }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import gSlide1 from '~/assets/images/IMG-20231005-WA0019.jpg'
import gSlide2 from '~/assets/images/IMG-20231020-WA0005.jpg'
import gSlide3 from '~/assets/images/IMG-20231020-WA0017.jpg'
import gradImg from '~/assets/images/Graduation2-700x660.jpg'
import sportsImg from '~/assets/images/IMG-20231020-WA0011.jpg'
import culturalImg from '~/assets/images/IMG-20231020-WA0007.jpg'

const gallerySlides = [
  { image: gSlide1, alt: 'Emort School Complex classroom moments' },
  { image: gSlide2, alt: 'Emort School Complex celebration' },
  { image: gSlide3, alt: 'Emort School Complex students' },
]

const featuredEvents = [
  {
    date: 'Graduation & Speech Day',
    title: 'Celebrating Our Young Graduates',
    description:
      'Parents, teachers, and students gathered to celebrate our graduating class with French and Russian recitations, awards, and joyful performances.',
    image: gradImg,
  },
  {
    date: 'Sports & Wellness',
    title: 'Inter-House Sports & Outdoor Games',
    description:
      'Learners built teamwork, confidence, and discipline through track races, football, and fun group activities on campus.',
    image: sportsImg,
  },
  {
    date: 'Cultural & Language Day',
    title: 'Multilingual & Cultural Showcase',
    description:
      'Students showcased their French and Russian skills alongside traditional Ghanaian music, dance, and storytelling.',
    image: culturalImg,
  },
]

// Load all unique school images from app/assets/images/
const imageModules = import.meta.glob('~/assets/images/*.{jpg,png}', {
  eager: true,
  import: 'default',
}) as Record<string, string>

const allPhotos = Object.entries(imageModules)
  .filter(([path]) => {
    const lower = path.toLowerCase()
    return (
      !lower.includes('300x200') &&
      !lower.includes('300x225') &&
      !lower.includes('300x60') &&
      !lower.includes('emot-new-logo') &&
      !lower.includes('emort-new-logo') &&
      !lower.includes('hp2-col-1-icon')
    )
  })
  .map(([, src], index) => ({
    src,
    alt: `Emort School Complex Photo ${index + 1}`,
  }))

const activePhoto = ref<{ src: string; alt: string } | null>(null)
</script>
