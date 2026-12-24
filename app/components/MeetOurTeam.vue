<template>
  <section id="team" class="py-16 sm:py-24 bg-[#f7f6f1]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-12">
        <div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
            Meet Our Team
          </h2>
        </div>
        <a
          href="https://emortschoolcomplex.com/about-us/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 text-sm font-bold text-emerald-900 hover:text-emerald-700 transition-colors"
        >
          <span>See all staff</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
          </svg>
        </a>
      </div>

      <!-- 4 Staff Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="member in staff"
          :key="member.name"
          class="bg-white rounded-2xl overflow-hidden border border-emerald-950/8 shadow-2xs hover:shadow-md transition-all"
        >
          <div class="aspect-square overflow-hidden bg-emerald-900">
            <img
              :src="member.image"
              :alt="member.name"
              class="w-full h-full object-cover object-top"
            />
          </div>
          <div class="p-5">
            <h3 class="text-base font-bold text-emerald-950">{{ member.name }}</h3>
            <p class="text-xs font-semibold text-emerald-700 mt-0.5">{{ member.role }}</p>
            <p class="text-xs text-emerald-950/65 mt-2">{{ member.classTaught }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import staff1 from '~/assets/images/IMG-20231018-WA0019.jpg'
import staff2 from '~/assets/images/IMG-20231018-WA0020.jpg'
import staff3 from '~/assets/images/IMG-20231018-WA0031.jpg'
import staff4 from '~/assets/images/IMG-20231020-WA0003.jpg'

const staff = [
  {
    name: 'Mrs. Grace Mensah',
    role: 'Head of Preschool',
    classTaught: 'Nursery & Kindergarten',
    image: staff1,
  },
  {
    name: 'Mr. Daniel Boateng',
    role: 'Senior Primary Educator',
    classTaught: 'Basic 4 – Basic 6',
    image: staff2,
  },
  {
    name: 'Mme. Claire Osei',
    role: 'French & Russian Lead',
    classTaught: 'All Grade Levels',
    image: staff3,
  },
  {
    name: 'Ms. Abigail Owusu',
    role: 'Lower Primary Teacher',
    classTaught: 'Basic 1 – Basic 3',
    image: staff4,
  },
]
</script>
