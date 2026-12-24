<template>
  <section id="about" class="py-16 sm:py-24 bg-[#f7f6f1]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <!-- Left: Properly fitted image cards -->
        <div class="lg:col-span-6 relative pb-6 sm:pb-8">
          <div class="relative rounded-tl-[3.5rem] rounded-br-[3.5rem] rounded-tr-2xl rounded-bl-2xl overflow-hidden shadow-xl aspect-[4/3] bg-emerald-900">
            <img
              :src="mainAboutImg"
              alt="Emort School Complex students and teachers"
              class="w-full h-full object-cover object-top"
            />
          </div>

          <!-- Overlapping secondary photo -->
          <div class="hidden sm:block absolute bottom-0 right-4 w-48 h-32 rounded-2xl overflow-hidden border-4 border-[#f7f6f1] shadow-lg bg-emerald-900">
            <img
              :src="subAboutImg"
              alt="Classroom learning at Emort"
              class="w-full h-full object-cover object-center"
            />
          </div>

        </div>

        <!-- Right: Editorial About Content aligned cleanly with button -->
        <div class="lg:col-span-6 flex flex-col items-start text-left">
          <h2 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-emerald-950 leading-tight mb-5">
            Nurturing young minds from
            <span class="font-serif-accent italic font-medium text-emerald-700">first steps</span>
            to bright futures
          </h2>

          <p class="text-base sm:text-lg text-emerald-950/75 leading-relaxed mb-7">
            Located in Ashaley Botwe – Adenta Housing Down, Accra, Emort School Complex provides a warm, structured, and faith-grounded environment where preschool and basic school learners grow in confidence, character, and academic excellence.
          </p>

          <!-- Clean horizontal highlight rows -->
          <div class="w-full space-y-3 mb-8">
            <div class="flex items-start gap-3.5 p-4 rounded-2xl bg-white border border-emerald-950/8 shadow-2xs">
              <span class="w-7 h-7 rounded-full bg-lime-400 text-emerald-950 flex items-center justify-center shrink-0 mt-0.5">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7" />
                </svg>
              </span>
              <div>
                <h3 class="text-sm font-bold text-emerald-950">Dedicated &amp; Caring Educators</h3>
                <p class="text-xs sm:text-sm text-emerald-950/70">Small, attentive classes where every child is known and supported.</p>
              </div>
            </div>

            <div class="flex items-start gap-3.5 p-4 rounded-2xl bg-white border border-emerald-950/8 shadow-2xs">
              <span class="w-7 h-7 rounded-full bg-lime-400 text-emerald-950 flex items-center justify-center shrink-0 mt-0.5">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7" />
                </svg>
              </span>
              <div>
                <h3 class="text-sm font-bold text-emerald-950">Multilingual &amp; Faith-Based</h3>
                <p class="text-xs sm:text-sm text-emerald-950/70">French and Russian language exposure paired with strong moral values.</p>
              </div>
            </div>
          </div>

          <a
            href="#programs"
            class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-emerald-950 hover:bg-emerald-900 text-white font-semibold text-sm transition-all"
          >
            <span>Discover School Life</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
            </svg>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import mainAboutImg from '~/assets/images/BGGXZPtrof7EJpAIiOIRUVmRV6PXAQizhQfmNAHJirs_plaintext_638320920953001128-1.jpg'
import subAboutImg from '~/assets/images/IMG-20231005-WA0069-300x200.jpg'
</script>
