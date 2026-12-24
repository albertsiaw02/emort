<template>
  <div>
    <HeroSlider
      title="French Language"
      subtitle="Unlocking Language Horizons: Our Dedicated French Language Program at E-Mort School Complex."
      :custom-slides="frenchSlides"
    />

    <!-- Section 1: Unlocking Language Horizons (Text left, Parallax Sharp-Edged Image right) -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
          <div class="lg:col-span-6 space-y-5 text-sm sm:text-base text-emerald-950/80 leading-relaxed">
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950 tracking-tight">
              Unlocking Language Horizons: Our French Language Program
            </h2>
            <p>
              At E-Mort School Complex, we believe in the power of education to open doors and broaden horizons. One of the many ways we accomplish this is through our dedicated French Language Program. Here’s how and why we offer French lessons and the incredible benefits they bring to our students:
            </p>
            <p>
              At E-Mort School Complex, our French Language Program is designed to provide students with a well-rounded and immersive learning experience. Led by Eric, our highly experienced and passionate French teacher, students benefit from a decade of his expertise in teaching French in Ghana, backed by a degree from the University of Yaounde, Cameroon. Our approach to teaching French is interactive and engaging, with a strong focus on developing conversational skills, expanding vocabulary, mastering grammar, and fostering cultural understanding.
            </p>
            <p>
              We understand that each student is unique, so we customize our curriculum to cater to individual needs and proficiency levels, whether they are beginners or have some prior knowledge of French. By enrolling in our French program, your child will not only enhance their communication abilities in a global context but also gain a deep appreciation for diverse cultures, contributing to tolerance and empathy. Furthermore, the cognitive and problem-solving skills acquired through learning French will contribute to their overall academic success.
            </p>
            <p>
              Additionally, proficiency in French opens doors to global opportunities across various careers, including international relations, business, and tourism, ensuring that your child has a bright and expansive future. Join us at E-Mort School Complex, where our French Language Program empowers students with skills and knowledge that will serve them throughout their lives, enabling them to thrive in an ever-changing world.
            </p>
          </div>

          <div class="lg:col-span-6 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="frenchClassImg" alt="French Language Program at Emort School Complex" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 2: Why French? -->
    <section class="py-16 sm:py-24 bg-[#244229] text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-white mb-10">Why French?</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Global Perspective</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              In today’s interconnected world, proficiency in multiple languages is a valuable asset. French, spoken by millions worldwide, is not only one of the official languages of Ghana but also an international language of diplomacy, business, and culture. Learning French opens up a world of opportunities for our students.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Cultural Enrichment</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              French is not just a language; it’s a gateway to the rich and diverse cultures of the French-speaking world. Through our French program, students gain a deeper understanding of art, literature, cuisine, and traditions from various Francophone countries.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Academic Advantage</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              Research shows that learning a second language enhances cognitive abilities, problem-solving skills, and creativity. French lessons at E-Mort School Complex contribute to our students’ overall academic growth.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import fSlide1 from '~/assets/images/IMG-20231005-WA0071.jpg'
import fSlide2 from '~/assets/images/IMG-20231005-WA0102-700x450.jpg'
import fSlide3 from '~/assets/images/IMG-20231005-WA0143.jpg'
import frenchClassImg from '~/assets/images/IMG-20231005-WA0069.jpg'

const frenchSlides = [
  { image: fSlide1, alt: 'French Language classroom at Emort' },
  { image: fSlide2, alt: 'Interactive French lessons' },
  { image: fSlide3, alt: 'Students learning French at Emort' },
]
</script>
