<template>
  <div>
    <HeroSlider
      title="Admissions 2026 / 2027"
      subtitle="Join the Emort School Complex family. Explore our simple enrollment steps, entry ages, required documents, and tuition options."
      :custom-slides="admissionsSlides"
    />

    <!-- Dedicated 4-Step Enrollment Checklist -->
    <section class="py-16 sm:py-24 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl mb-12">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-3">
            Enrollment Process
          </h2>
          <p class="text-base text-emerald-950/75">
            Our admissions team makes joining Emort straightforward and welcoming for every family.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(step, idx) in enrollmentSteps"
            :key="step.title"
            class="bg-white rounded-2xl p-6 border border-emerald-950/10 shadow-2xs"
          >
            <span class="inline-flex items-center justify-center w-10 h-10 rounded-full bg-emerald-950 text-lime-400 font-extrabold text-sm mb-4">
              0{{ idx + 1 }}
            </span>
            <h3 class="text-lg font-bold text-emerald-950 mb-2">{{ step.title }}</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">{{ step.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Entry Ages & Required Documents -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-6 space-y-6">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
              Entry Ages &amp; Required Documents
            </h2>
            <div class="space-y-4">
              <div class="p-5 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
                <h3 class="text-base font-bold text-emerald-950">Preschool (Crèche, Nursery &amp; KG)</h3>
                <p class="text-sm text-emerald-950/75 mt-1">Ages 18 months – 5 years • Early literacy, numeracy, and French &amp; Russian exposure.</p>
              </div>
              <div class="p-5 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
                <h3 class="text-base font-bold text-emerald-950">Lower Primary (Basic 1 – Basic 3)</h3>
                <p class="text-sm text-emerald-950/75 mt-1">Ages 6 – 8 years • Core English, Mathematics, Science, ICT, French, and Russian.</p>
              </div>
              <div class="p-5 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
                <h3 class="text-base font-bold text-emerald-950">Upper Primary (Basic 4 – Basic 6)</h3>
                <p class="text-sm text-emerald-950/75 mt-1">Ages 9 – 12 years • Critical thinking, leadership, and exam readiness.</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-emerald-950 text-white space-y-2">
              <h3 class="text-base font-bold text-lime-400">Documents Needed</h3>
              <ul class="text-sm text-white/85 space-y-1.5 list-disc list-inside">
                <li>Copy of child’s birth certificate</li>
                <li>2 recent passport-sized photographs</li>
                <li>Previous school report (for transfer pupils)</li>
                <li>Completed Emort admission form</li>
              </ul>
            </div>
          </div>

          <div class="lg:col-span-6 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="admissionsFeatureImg" alt="Students at Emort School Complex" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Admissions CTA -->
    <section class="py-16 bg-[#244229] text-white text-center">
      <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 space-y-5">
        <h2 class="text-2xl sm:text-3xl font-extrabold">Ready to Secure Your Child’s Place?</h2>
        <p class="text-sm sm:text-base text-white/85">
          Book a campus tour in Ashaley Botwe or call our admissions office on +233 54 748 5881.
        </p>
        <NuxtLink
          to="/contact"
          class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-lime-400 hover:bg-lime-300 text-emerald-950 font-bold text-sm transition-colors"
        >
          Book a Campus Tour
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import aSlide1 from '~/assets/images/IMG-20231005-WA0018.jpg'
import aSlide2 from '~/assets/images/IMG-20231005-WA0040-700x660.jpg'
import aSlide3 from '~/assets/images/Graduation2-700x660.jpg'
import admissionsFeatureImg from '~/assets/images/IMG-20231005-WA0072-700x660.jpg'

const admissionsSlides = [
  { image: aSlide1, alt: 'Emort School Complex admissions' },
  { image: aSlide2, alt: 'Happy learners at Emort' },
  { image: aSlide3, alt: 'Graduation ceremony at Emort' },
]

const enrollmentSteps = [
  {
    title: 'Pick Up or Request Form',
    description: 'Collect an admission form at our Ashaley Botwe office or request one via WhatsApp.',
  },
  {
    title: 'Submit Documents',
    description: 'Provide the birth certificate, passport photos, and previous academic report.',
  },
  {
    title: 'Friendly Assessment',
    description: 'Your child meets our teachers for a relaxed placement chat and campus tour.',
  },
  {
    title: 'Confirm Enrollment',
    description: 'Complete fee payment via our flexible electronic options to reserve your seat.',
  },
]
</script>
