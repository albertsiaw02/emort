<template>
  <section id="faq" class="py-16 sm:py-24 bg-white">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight">
          Common Questions
        </h2>
      </div>

      <!-- Single column accordion -->
      <div class="space-y-3">
        <div
          v-for="(faq, idx) in faqs"
          :key="faq.question"
          class="rounded-2xl border border-emerald-950/10 bg-[#f7f6f1]/60 overflow-hidden"
        >
          <button
            type="button"
            @click="toggle(idx)"
            class="w-full flex items-center justify-between gap-4 px-5 py-4 text-left font-bold text-emerald-950 text-sm sm:text-base hover:bg-emerald-950/5 transition-colors"
          >
            <span>{{ faq.question }}</span>
            <span class="shrink-0 w-7 h-7 rounded-full bg-white border border-emerald-950/10 flex items-center justify-center text-emerald-950 text-lg leading-none">
              {{ openIndex === idx ? '−' : '+' }}
            </span>
          </button>
          <div
            v-if="openIndex === idx"
            class="px-5 pb-4 pt-1 text-sm text-emerald-950/80 leading-relaxed"
          >
            {{ faq.answer }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const openIndex = ref<number | null>(0)

const toggle = (idx: number) => {
  openIndex.value = openIndex.value === idx ? null : idx
}

const faqs = [
  {
    question: 'What are the school fees and payment options?',
    answer:
      'Tuition varies by grade level (Preschool vs. Basic School) and is payable per term. Flexible installment plans are available through our accounts office upon admission.',
  },
  {
    question: 'What ages do you accept?',
    answer:
      'We welcome children from 18 months in our Crèche/Nursery up to Basic 6 (around age 11–12), with age-appropriate classrooms for each stage.',
  },
  {
    question: 'What are your school hours?',
    answer:
      'Gates open at 7:30 AM. Regular classes run from 8:00 AM to 2:30 PM, with supervised after-school clubs and pick-up until 3:30 PM (Monday to Friday).',
  },
  {
    question: 'Is there a required school uniform?',
    answer:
      'Yes. Students wear the official Emort School Complex uniform on regular days and our branded PE kit on sports days. Uniforms are available at the school office.',
  },
  {
    question: 'How do you ensure child safety on campus?',
    answer:
      'Our campus in Ashaley Botwe is gated with controlled entry, supervised playgrounds, verified parent pick-up, and caring staff trained in child safety.',
  },
]
</script>
