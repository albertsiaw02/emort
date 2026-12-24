<template>
  <section id="parents-voices" class="py-16 sm:py-24 bg-emerald-950/5">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
          Parents’ Voices
        </h2>
      </div>

      <!-- 3 static quote cards all visible -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <blockquote
          v-for="voice in voices"
          :key="voice.parent"
          class="bg-white rounded-3xl p-7 border border-emerald-950/8 shadow-xs flex flex-col justify-between"
        >
          <div>
            <span class="text-3xl font-serif-accent text-lime-500 leading-none">“</span>
            <p class="text-sm sm:text-base text-emerald-950/85 leading-relaxed mt-2 mb-6">
              {{ voice.quote }}
            </p>
          </div>
          <footer class="pt-4 border-t border-emerald-950/10">
            <p class="text-sm font-bold text-emerald-950">{{ voice.parent }}</p>
            <p class="text-xs text-emerald-700 font-medium mt-0.5">{{ voice.level }}</p>
          </footer>
        </blockquote>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const voices = [
  {
    quote:
      'My daughter started at Emort shy and quiet, and within one term she was speaking simple French phrases and excited to go to school every morning.',
    parent: 'Mrs. Akua Frimpong',
    level: 'Parent of Kindergarten 2 Student',
  },
  {
    quote:
      'The teachers genuinely know our children. The blend of strong academics, discipline, and faith-based values makes Emort stand out in Ashaley Botwe.',
    parent: 'Mr. Samuel Adjei',
    level: 'Parent of Basic 3 Student',
  },
  {
    quote:
      'Knowing my son is in a safe, clean preschool with caring staff gives me peace of mind at work. We couldn’t have chosen a better school.',
    parent: 'Mrs. Priscilla Darko',
    level: 'Parent of Nursery 1 Student',
  },
]
</script>
