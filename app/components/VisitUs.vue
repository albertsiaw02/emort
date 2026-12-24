<template>
  <section id="visit-us" class="py-16 sm:py-24 bg-[#f7f6f1]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-emerald-950 tracking-tight mb-3">
          Book a Campus Tour
        </h2>
        <p class="text-sm sm:text-base text-emerald-950/75">
          Come see our classrooms, meet our teachers, and experience Emort School Complex in person.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <!-- Left Column: Address, Hours, Phone/WhatsApp, Map -->
        <div class="lg:col-span-6 bg-white rounded-3xl p-6 sm:p-8 border border-emerald-950/10 shadow-xs space-y-6">
          <div>
            <h3 class="text-lg font-bold text-emerald-950 mb-1">Campus Address</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Ashaley Botwe – Adenta Housing Down, Aviation Road, Ayaben Street (Digital Address: J268 Adenta), Accra, Ghana
            </p>
          </div>

          <div>
            <h3 class="text-lg font-bold text-emerald-950 mb-1">School Hours</h3>
            <p class="text-sm text-emerald-950/75">Monday – Friday: 7:30 AM – 3:30 PM</p>
          </div>

          <div class="flex flex-wrap gap-3">
            <a
              href="tel:+233547485881"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-emerald-950 hover:bg-emerald-900 text-white text-sm font-semibold transition-colors"
            >
              <span>Call +233 54 748 5881</span>
            </a>
            <a
              href="https://wa.me/233547485881"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-lime-400 hover:bg-lime-300 text-emerald-950 text-sm font-bold transition-colors"
            >
              <span>WhatsApp Us</span>
            </a>
          </div>

          <!-- Embedded Map -->
          <div class="rounded-2xl overflow-hidden border border-emerald-950/10 h-56 bg-emerald-950/5">
            <iframe
              title="Emort School Complex Location Map"
              src="https://www.google.com/maps?q=Ashaley+Botwe+Adenta+Accra+Ghana&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            />
          </div>
        </div>

        <!-- Right Column: Short Booking Form -->
        <div class="lg:col-span-6 bg-white rounded-3xl p-6 sm:p-8 border border-emerald-950/10 shadow-xs">
          <h3 class="text-xl font-bold text-emerald-950 mb-2">Schedule Your Visit</h3>
          <p class="text-sm text-emerald-950/70 mb-6">
            Fill in your details below and our admissions team will confirm your tour.
          </p>

          <form @submit.prevent="handleSubmit" class="space-y-4">
            <div>
              <label for="parent-name" class="block text-xs font-bold uppercase tracking-wider text-emerald-950/80 mb-1.5">
                Parent / Guardian Name
              </label>
              <input
                id="parent-name"
                v-model="form.name"
                type="text"
                required
                placeholder="e.g. Mrs. Akua Mensah"
                class="w-full px-4 py-3 rounded-xl border border-emerald-950/15 bg-[#f7f6f1]/50 text-sm text-emerald-950 focus:outline-none focus:ring-2 focus:ring-lime-400"
              />
            </div>

            <div>
              <label for="parent-phone" class="block text-xs font-bold uppercase tracking-wider text-emerald-950/80 mb-1.5">
                Phone Number
              </label>
              <input
                id="parent-phone"
                v-model="form.phone"
                type="tel"
                required
                placeholder="e.g. +233 54 000 0000"
                class="w-full px-4 py-3 rounded-xl border border-emerald-950/15 bg-[#f7f6f1]/50 text-sm text-emerald-950 focus:outline-none focus:ring-2 focus:ring-lime-400"
              />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="child-age" class="block text-xs font-bold uppercase tracking-wider text-emerald-950/80 mb-1.5">
                  Child’s Age
                </label>
                <input
                  id="child-age"
                  v-model="form.childAge"
                  type="text"
                  required
                  placeholder="e.g. 4 years"
                  class="w-full px-4 py-3 rounded-xl border border-emerald-950/15 bg-[#f7f6f1]/50 text-sm text-emerald-950 focus:outline-none focus:ring-2 focus:ring-lime-400"
                />
              </div>

              <div>
                <label for="preferred-date" class="block text-xs font-bold uppercase tracking-wider text-emerald-950/80 mb-1.5">
                  Preferred Date
                </label>
                <input
                  id="preferred-date"
                  v-model="form.date"
                  type="date"
                  required
                  class="w-full px-4 py-3 rounded-xl border border-emerald-950/15 bg-[#f7f6f1]/50 text-sm text-emerald-950 focus:outline-none focus:ring-2 focus:ring-lime-400"
                />
              </div>
            </div>

            <button
              type="submit"
              class="w-full py-3.5 rounded-full bg-emerald-950 hover:bg-emerald-900 text-white font-bold text-sm sm:text-base transition-colors mt-2"
            >
              Book Campus Tour
            </button>

            <p
              v-if="submitted"
              class="text-sm font-semibold text-emerald-800 bg-lime-400/25 px-4 py-3 rounded-xl text-center"
            >
              Thank you, {{ form.name }}! We have received your tour request and will call you shortly.
            </p>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  phone: '',
  childAge: '',
  date: '',
})

const submitted = ref(false)

const handleSubmit = () => {
  submitted.value = true
}
</script>
