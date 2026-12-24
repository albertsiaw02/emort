<template>
  <section id="day-at-emort" class="py-16 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
          A Day at Emort
        </h2>
      </div>

      <!-- Timeline left + Large classroom photo right -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-12">
        <div class="lg:col-span-5">
          <ol class="relative border-l-2 border-emerald-950/15 ml-3 space-y-6">
            <li v-for="slot in timeline" :key="slot.time" class="pl-6 relative">
              <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-lime-400 border-2 border-white shadow-xs" />
              <p class="text-xs font-bold uppercase tracking-wider text-emerald-700">{{ slot.time }}</p>
              <h3 class="text-base font-bold text-emerald-950 mt-0.5">{{ slot.title }}</h3>
              <p class="text-sm text-emerald-950/70 mt-0.5">{{ slot.detail }}</p>
            </li>
          </ol>
        </div>

        <div class="lg:col-span-7">
          <div class="rounded-3xl overflow-hidden shadow-lg aspect-[16/10] bg-emerald-900">
            <img
              :src="classroomImg"
              alt="Classroom learning at Emort School Complex"
              class="w-full h-full object-cover"
            />
          </div>
        </div>
      </div>

      <!-- Small photo tiles below for activities -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
        <div
          v-for="tile in activityTiles"
          :key="tile.label"
          class="group relative rounded-2xl overflow-hidden aspect-[4/3] bg-emerald-950"
        >
          <img
            :src="tile.image"
            :alt="tile.label"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-transparent" />
          <span class="absolute bottom-3 left-3 text-xs sm:text-sm font-bold text-white">
            {{ tile.label }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import classroomImg from '~/assets/images/IMG-20231005-WA0071.jpg'
import artsImg from '~/assets/images/IMG-20231005-WA0076-300x200.jpg'
import sportsImg from '~/assets/images/IMG-20231020-WA0011.jpg'
import langImg from '~/assets/images/IMG-russain4.webp'
import playImg from '~/assets/images/IMG-20231005-WA0136-300x200.jpg'

const timeline = [
  {
    time: '7:30 AM – 8:00 AM',
    title: 'Warm Arrival & Morning Devotion',
    detail: 'Smiling greetings at the gate, assembly, and faith-based morning reflection.',
  },
  {
    time: '8:00 AM – 10:30 AM',
    title: 'Core Literacy & Numeracy',
    detail: 'Focused classroom sessions tailored to each age group and learning pace.',
  },
  {
    time: '10:30 AM – 11:15 AM',
    title: 'Snack & Outdoor Play',
    detail: 'Supervised playground time where friendships and motor skills grow.',
  },
  {
    time: '11:15 AM – 1:30 PM',
    title: 'French, Russian & Discovery',
    detail: 'Interactive language immersion, science exploration, and creative projects.',
  },
  {
    time: '2:00 PM – 3:30 PM',
    title: 'Clubs, Arts & Closing Time',
    detail: 'Music, sports, homework support, and safe parent pick-up.',
  },
]

const activityTiles = [
  { label: 'Creative Arts', image: artsImg },
  { label: 'Sports & Games', image: sportsImg },
  { label: 'French & Russian', image: langImg },
  { label: 'Safe Playtime', image: playImg },
]
</script>
