<template>
  <footer class="bg-[#155233] text-white pt-16 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Top Link Columns (matching reference layout) -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-8 pb-12 border-b border-white/15">
        <!-- Column 1: School -->
        <div>
          <h3 class="text-sm font-bold text-white mb-4">School</h3>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><NuxtLink to="/about" class="hover:text-white transition-colors">About us</NuxtLink></li>
            <li><NuxtLink to="/staff" class="hover:text-white transition-colors">Our Team</NuxtLink></li>
            <li><NuxtLink to="/admissions" class="hover:text-white transition-colors">FAQs</NuxtLink></li>
            <li><NuxtLink to="/contact" class="hover:text-white transition-colors">Contact</NuxtLink></li>
          </ul>
        </div>

        <!-- Column 2: Programs -->
        <div>
          <h3 class="text-sm font-bold text-white mb-4">Programs</h3>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><NuxtLink to="/academics" class="hover:text-white transition-colors">Academics</NuxtLink></li>
            <li><NuxtLink to="/french" class="hover:text-white transition-colors">French Program</NuxtLink></li>
            <li><NuxtLink to="/russian" class="hover:text-white transition-colors">Russian Program</NuxtLink></li>
            <li><NuxtLink to="/gallery" class="hover:text-white transition-colors">School Life</NuxtLink></li>
          </ul>
        </div>

        <!-- Column 3: Admissions -->
        <div>
          <h3 class="text-sm font-bold text-white mb-4">Admissions</h3>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><NuxtLink to="/admissions" class="hover:text-white transition-colors">How to Apply</NuxtLink></li>
            <li><NuxtLink to="/academics" class="hover:text-white transition-colors">A Day at Emort</NuxtLink></li>
            <li><NuxtLink to="/gallery" class="hover:text-white transition-colors">Gallery</NuxtLink></li>
            <li><NuxtLink to="/news" class="hover:text-white transition-colors">News &amp; Events</NuxtLink></li>
          </ul>
        </div>

        <!-- Column 4: Community -->
        <div>
          <h3 class="text-sm font-bold text-white mb-4">Community</h3>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><NuxtLink to="/#parents-voices" class="hover:text-white transition-colors">Parents’ Voices</NuxtLink></li>
            <li><NuxtLink to="/about" class="hover:text-white transition-colors">Our History</NuxtLink></li>
            <li><NuxtLink to="/admissions" class="hover:text-white transition-colors">Safe Preschool</NuxtLink></li>
            <li><NuxtLink to="/contact" class="hover:text-white transition-colors">Book a Tour</NuxtLink></li>
          </ul>
        </div>

        <!-- Column 5: Contact -->
        <div class="col-span-2 sm:col-span-1">
          <h3 class="text-sm font-bold text-white mb-4">Contact</h3>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><a href="mailto:info@emortschoolcomplex.com" class="hover:text-white transition-colors break-all">info@emortschoolcomplex.com</a></li>
            <li><a href="tel:+233547485881" class="hover:text-white transition-colors">+233 54 748 5881</a></li>
            <li><a href="tel:+233204107406" class="hover:text-white transition-colors">+233 20 410 7406</a></li>
          </ul>
        </div>
      </div>

      <!-- Middle Row: Address & Copyright on left, Social Icons on right -->
      <div class="py-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
        <div class="space-y-2 text-sm text-white/85">
          <p>Ashaley Botwe – Adenta Housing Down, Aviation Road, Ayaben Street, Accra, Ghana.</p>
          <p>&copy; {{ currentYear }} Emort School Complex. All Rights Reserved.</p>
        </div>

        <div class="flex items-center gap-3 shrink-0">
          <NuxtLink
            to="/"
            aria-label="Emort Home"
            class="w-9 h-9 rounded-full bg-white text-[#155233] hover:bg-lime-300 flex items-center justify-center transition-colors"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9" />
            </svg>
          </NuxtLink>
          <a
            href="https://wa.me/233547485881"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="WhatsApp"
            class="w-9 h-9 rounded-full bg-white text-[#155233] hover:bg-lime-300 flex items-center justify-center transition-colors"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
            </svg>
          </a>
          <a
            href="tel:+233547485881"
            aria-label="Phone"
            class="w-9 h-9 rounded-full bg-white text-[#155233] hover:bg-lime-300 flex items-center justify-center transition-colors"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
          </a>
        </div>
      </div>

      <!-- Giant Watermark Brand Text at Bottom (matching reference) -->
      <div class="select-none pointer-events-none pt-2 -mb-4 sm:-mb-7 text-center">
        <span class="block text-[22vw] sm:text-[18vw] lg:text-[13rem] font-extrabold tracking-tight leading-none text-white/10">
          Emort
        </span>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
const currentYear = new Date().getFullYear()
</script>
