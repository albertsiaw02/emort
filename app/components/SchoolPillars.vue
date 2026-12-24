<template>
  <section id="programs" class="py-16 sm:py-24 bg-[#f2f4f0]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-12">
        <div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
            Life, Learning &amp; Growth
          </h2>
        </div>
        <p class="max-w-md text-sm sm:text-base text-emerald-950/75">
          Every part of our school is designed to help your child thrive—inside the classroom and beyond.
        </p>
      </div>

      <!-- 3 Pillar Cards (matching UI template's 3-column image cards) -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <article
          v-for="pillar in pillars"
          :key="pillar.title"
          class="group bg-white rounded-3xl overflow-hidden border border-emerald-950/8 shadow-xs hover:shadow-xl transition-all duration-300 flex flex-col"
        >
          <div class="relative h-60 overflow-hidden">
            <img
              :src="pillar.image"
              :alt="pillar.title"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-emerald-950/80 via-emerald-950/20 to-transparent" />
            <div class="absolute bottom-4 left-5 right-5 flex items-center justify-between">
              <h3 class="text-xl font-bold text-white">{{ pillar.title }}</h3>
              <a
                :href="pillar.link"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="Learn more"
                class="w-9 h-9 rounded-full bg-lime-400 text-emerald-950 flex items-center justify-center shrink-0 group-hover:bg-lime-300 transition-colors"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M7 17L17 7M17 7H8M17 7v9" />
                </svg>
              </a>
            </div>
          </div>

          <div class="p-6 flex-1 flex flex-col justify-between">
            <p class="text-sm text-emerald-950/80 leading-relaxed mb-5">
              {{ pillar.description }}
            </p>
            <a
              :href="pillar.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 text-sm font-bold text-emerald-800 hover:text-emerald-950 transition-colors"
            >
              <span>Learn More</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
              </svg>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import schoolLifeImg from '~/assets/images/IMG-20231005-WA0072-700x660.jpg'
import academicsImg from '~/assets/images/IMG-20231005-WA0102-700x450.jpg'
import extraImg from '~/assets/images/IMG-20231020-WA0011.jpg'

const pillars = [
  {
    title: 'School Life',
    description:
      'At Emort, your child finds a vibrant school life—where friendships thrive, diversity is celebrated, and emotional growth is nurtured. Emort isn’t just a school; it’s a supportive home where children flourish socially and emotionally.',
    image: schoolLifeImg,
    link: '/about',
  },
  {
    title: 'Academics',
    description:
      'Emort ensures top-tier education—where dedicated educators, tailored programs, and critical thinking prepare students for a lifetime of learning. Parents make a wise choice for their child’s future, securing academic excellence and a strong foundation for success.',
    image: academicsImg,
    link: '/about',
  },
  {
    title: 'Extracurricular Activities',
    description:
      'Choose Emort for diverse extracurriculars that go beyond academics. From arts to sports, our activities foster teamwork, discipline, and passion. Parents invest in well-rounded development, ensuring their child explores talents and gains vital life skills.',
    image: extraImg,
    link: '/about',
  },
]
</script>
