<template>
  <section id="gallery" class="py-16 sm:py-24 bg-[#f7f6f1]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
        <div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
            Gallery Highlights
          </h2>
        </div>
        <button
          type="button"
          @click="showFullGallery = true"
          class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-emerald-950 hover:bg-emerald-900 text-white text-sm font-semibold transition-colors self-start sm:self-auto"
        >
          <span>Open Full Gallery</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4" />
          </svg>
        </button>
      </div>

      <!-- Mixed-size bento grid of 7 photos -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 auto-rows-[160px] sm:auto-rows-[200px]">
        <button
          v-for="(photo, idx) in photos"
          :key="idx"
          type="button"
          @click="activePhoto = photo"
          :class="[
            'group relative rounded-2xl overflow-hidden bg-emerald-900 focus:outline-none focus:ring-2 focus:ring-lime-400',
            photo.span,
          ]"
        >
          <img
            :src="photo.src"
            :alt="photo.alt"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
          />
          <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition-colors flex items-end p-3">
            <span class="opacity-0 group-hover:opacity-100 text-xs font-semibold text-white bg-black/55 px-2.5 py-1 rounded-full transition-opacity">
              Tap to enlarge
            </span>
          </div>
        </button>
      </div>
    </div>

    <!-- Enlarge Lightbox Modal -->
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

    <!-- Full Gallery Modal -->
    <div
      v-if="showFullGallery"
      @click="showFullGallery = false"
      class="fixed inset-0 z-50 bg-black/85 backdrop-blur-xs flex items-center justify-center p-4"
    >
      <div
        @click.stop
        class="bg-white rounded-3xl max-w-5xl w-full max-h-[85vh] overflow-y-auto p-6 sm:p-8"
      >
        <div class="flex items-center justify-between mb-6">
          <h3 class="text-2xl font-extrabold text-emerald-950">Emort School Gallery</h3>
          <button
            type="button"
            @click="showFullGallery = false"
            class="px-3.5 py-1.5 rounded-full bg-emerald-950 text-white text-xs font-bold"
          >
            Close ✕
          </button>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-3 gap-4">
          <div
            v-for="(photo, idx) in photos"
            :key="`full-${idx}`"
            class="rounded-xl overflow-hidden aspect-[4/3] bg-emerald-900"
          >
            <img :src="photo.src" :alt="photo.alt" class="w-full h-full object-cover" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import g1 from '~/assets/images/IMG-20231005-WA0019.jpg'
import g2 from '~/assets/images/IMG-20231005-WA0143.jpg'
import g3 from '~/assets/images/IMG-20231020-WA0011.jpg'
import g4 from '~/assets/images/IMG-20231020-WA0013.jpg'
import g5 from '~/assets/images/IMG-20231020-WA0017.jpg'
import g6 from '~/assets/images/WhatsApp-Image-2023-10-05-at-08.40.20_47965c0b-700x660.jpg'
import g7 from '~/assets/images/eY9mXMmYsy7B0ZhVuoqH-vMinynvj65i8NJm6fmWDNs_plaintext_638320920283458961-700x450.jpg'

const photos = [
  { src: g1, alt: 'Students collaborating in class', span: 'col-span-2 row-span-2' },
  { src: g2, alt: 'Preschool creative learning', span: 'col-span-1 row-span-1' },
  { src: g3, alt: 'Outdoor school activities', span: 'col-span-1 row-span-1' },
  { src: g4, alt: 'Cultural and language day', span: 'col-span-1 row-span-2' },
  { src: g5, alt: 'Happy learners at Emort', span: 'col-span-1 row-span-1' },
  { src: g6, alt: 'School assembly and teamwork', span: 'col-span-1 row-span-1' },
  { src: g7, alt: 'Emort School Complex campus', span: 'col-span-2 md:col-span-1 row-span-1' },
]

const activePhoto = ref<{ src: string; alt: string } | null>(null)
const showFullGallery = ref(false)
</script>
