<template>
  <section id="how-to-apply" class="py-16 sm:py-24 bg-[#f7f6f1]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-14">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-3">
          How to Apply
        </h2>
        <p class="text-sm sm:text-base text-emerald-950/75">
          Joining the Emort family is simple. Follow these four steps to secure your child’s place.
        </p>
      </div>

      <!-- 4 numbered steps joined by a line -->
      <div class="relative grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
        <!-- Connecting line (desktop) -->
        <div class="hidden md:block absolute top-7 left-[12%] right-[12%] h-0.5 bg-emerald-950/15 z-0" />

        <div
          v-for="(step, idx) in steps"
          :key="step.title"
          class="relative z-10 flex flex-col items-center text-center"
        >
          <div class="w-14 h-14 rounded-full bg-emerald-950 text-lime-400 font-extrabold text-lg flex items-center justify-center shadow-md mb-4 border-4 border-[#f7f6f1]">
            0{{ idx + 1 }}
          </div>
          <h3 class="text-base font-bold text-emerald-950 mb-1.5">{{ step.title }}</h3>
          <p class="text-sm text-emerald-950/70 max-w-xs">{{ step.description }}</p>
        </div>
      </div>

      <!-- Large Apply Now button + Admission year + Form download link -->
      <div class="flex flex-col items-center text-center gap-4">
        <a
          href="#visit-us"
          class="inline-flex items-center justify-center gap-2.5 px-10 py-4 rounded-full bg-lime-400 hover:bg-lime-300 text-emerald-950 font-extrabold text-base sm:text-lg shadow-lg shadow-lime-400/25 transition-all"
        >
          <span>Apply Now</span>
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </a>
        <div class="flex flex-wrap items-center justify-center gap-3 text-xs sm:text-sm text-emerald-950/75">
          <span class="font-semibold text-emerald-950">Admission Year: {{ admissionYear }}</span>
          <span aria-hidden="true">•</span>
          <a
            href="https://emortschoolcomplex.com/"
            target="_blank"
            rel="noopener noreferrer"
            class="underline font-semibold text-emerald-800 hover:text-emerald-950"
          >
            Download Admission Form (PDF)
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const admissionYear = '2026 / 2027'

const steps = [
  {
    title: 'Download or Fill Form',
    description: 'Pick up an admission form at our office or download it online.',
  },
  {
    title: 'Submit Documents',
    description: 'Provide your child’s birth certificate, passport photos, and previous report.',
  },
  {
    title: 'Visit the School',
    description: 'Tour our classrooms, meet our teachers, and complete a friendly assessment.',
  },
  {
    title: 'Confirm the Place',
    description: 'Receive your offer letter and complete enrollment to reserve your seat.',
  },
]
</script>
