<template>
  <div>
    <HeroSlider
      title="Meet Our Staff"
      subtitle="Dedicated, qualified, and caring educators committed to nurturing every child’s potential."
      :custom-slides="staffSlides"
    />

    <section class="py-16 sm:py-24 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12 max-w-2xl">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-3">
            Our Educators &amp; Leadership
          </h2>
          <p class="text-base text-emerald-950/75">
            Our team delivers education with precision, punctuality, and genuine care for every pupil.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="member in allStaff"
            :key="member.name"
            class="bg-white rounded-2xl overflow-hidden border border-emerald-950/8 shadow-2xs hover:shadow-md transition-all"
          >
            <div class="aspect-square overflow-hidden bg-emerald-900">
              <img :src="member.image" :alt="member.name" class="w-full h-full object-cover object-top" />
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
  </div>
</template>

<script setup lang="ts">
import sSlide1 from '~/assets/images/IMG-20231018-WA0019.jpg'
import sSlide2 from '~/assets/images/IMG-20231018-WA0020.jpg'
import sSlide3 from '~/assets/images/IMG-20231018-WA0031.jpg'
import staff4 from '~/assets/images/IMG-20231020-WA0003.jpg'
import staff5 from '~/assets/images/IMG-20231020-WA0005.jpg'
import staff6 from '~/assets/images/IMG-20231020-WA0007.jpg'

const staffSlides = [
  { image: sSlide1, alt: 'Emort School Complex staff' },
  { image: sSlide2, alt: 'Dedicated teachers at Emort' },
  { image: sSlide3, alt: 'Language educators at Emort' },
]

const allStaff = [
  { name: 'Mrs. Grace Mensah', role: 'Head of Preschool', classTaught: 'Nursery & Kindergarten', image: sSlide1 },
  { name: 'Mr. Daniel Boateng', role: 'Senior Primary Educator', classTaught: 'Basic 4 – Basic 6', image: sSlide2 },
  { name: 'Mme. Claire Osei', role: 'French & Russian Lead', classTaught: 'All Grade Levels', image: sSlide3 },
  { name: 'Ms. Abigail Owusu', role: 'Lower Primary Teacher', classTaught: 'Basic 1 – Basic 3', image: staff4 },
  { name: 'Anastasia Papov', role: 'Russian Language Instructor', classTaught: 'Russian Initiative', image: staff5 },
  { name: 'Mr. Eric', role: 'French Language Teacher', classTaught: 'French Program', image: staff6 },
]
</script>
