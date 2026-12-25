<template>
  <div>
    <HeroSlider
      title="Academics & Curriculum"
      subtitle="Tailored programs, critical thinking, and multilingual excellence preparing students for a lifetime of learning."
      :custom-slides="academicSlides"
    />

    <!-- Academic Divisions -->
    <section class="py-16 sm:py-24 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl mb-12">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-3">
            Academic Divisions
          </h2>
          <p class="text-base text-emerald-950/75">
            Structured learning stages designed to build curiosity, discipline, and confidence at every age.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="bg-white rounded-3xl p-7 border border-emerald-950/10 shadow-2xs space-y-3">
            <h3 class="text-xl font-bold text-emerald-950">Preschool</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Phonics, early numeracy, sensory play, storytelling, and joyful introduction to French and Russian greetings.
            </p>
          </div>
          <div class="bg-white rounded-3xl p-7 border border-emerald-950/10 shadow-2xs space-y-3">
            <h3 class="text-xl font-bold text-emerald-950">Lower Primary</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Strong literacy and numeracy foundations, hands-on science, ICT basics, and conversational French &amp; Russian.
            </p>
          </div>
          <div class="bg-white rounded-3xl p-7 border border-emerald-950/10 shadow-2xs space-y-3">
            <h3 class="text-xl font-bold text-emerald-950">Upper Primary</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Analytical problem-solving, project-based learning, leadership skills, and thorough preparation for junior high.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Multilingual & Co-Curricular Split -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-6 space-y-5">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
              A Strong Academic Foundation
            </h2>
            <p class="text-base text-emerald-950/75 leading-relaxed">
              Our curriculum blends Ghana Education Service (GES) standards with modern, interactive teaching methods—ensuring every learner builds confidence in reading, mathematics, science, and technology.
            </p>
            <ul class="space-y-3 text-sm sm:text-base text-emerald-950/80">
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-lime-500 mt-2 shrink-0" />
                <span><strong>Core Subjects:</strong> English Language, Mathematics, Integrated Science, Social Studies, and ICT.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-lime-500 mt-2 shrink-0" />
                <span><strong>Multilingual Edge:</strong> Dedicated French and Russian language instruction from early years.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-lime-500 mt-2 shrink-0" />
                <span><strong>Character &amp; Faith:</strong> Moral education grounded in our motto, “In God we build generation.”</span>
              </li>
            </ul>
            <div class="pt-3 flex flex-wrap gap-3">
              <NuxtLink to="/french" class="px-5 py-2.5 rounded-full bg-emerald-950 text-white text-sm font-semibold hover:bg-emerald-900 transition-colors">
                Explore French Program
              </NuxtLink>
              <NuxtLink to="/russian" class="px-5 py-2.5 rounded-full bg-lime-400 text-emerald-950 text-sm font-bold hover:bg-lime-300 transition-colors">
                Explore Russian Program
              </NuxtLink>
            </div>
          </div>

          <div class="lg:col-span-6 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="academicFeatureImg" alt="Classroom academics at Emort" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import acSlide1 from '~/assets/images/IMG-20231005-WA0021.jpg'
import acSlide2 from '~/assets/images/IMG-20231005-WA0102-700x450.jpg'
import acSlide3 from '~/assets/images/IMG-20231005-WA0071.jpg'
import academicFeatureImg from '~/assets/images/IMG-20231005-WA0102-700x450.jpg'

const academicSlides = [
  { image: acSlide1, alt: 'Students in class at Emort' },
  { image: acSlide2, alt: 'Academic excellence at Emort' },
  { image: acSlide3, alt: 'Interactive learning' },
]
</script>
