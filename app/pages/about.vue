<template>
  <div>
    <HeroSlider
      title="About Emort School Complex"
      subtitle="Know Us Better — Established in 2018 in Ashaley Botwe, Accra, with a mission to deliver inclusive, faith-grounded, and high-quality education."
      :custom-slides="aboutSlides"
    />

    <!-- Emort's History (3-column layout matching UI) -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12">
          <div class="lg:col-span-3">
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950 tracking-tight">
              Emort’s History
            </h2>
          </div>

          <div class="lg:col-span-4 space-y-4 text-sm sm:text-base text-emerald-950/80 leading-relaxed">
            <p>
              The E-Mort School Complex was officially established in September 2018, following its registration in 2017. The school’s primary objective is to deliver high-quality education to students worldwide, aligning with Ghana’s pursuit of Sustainable Development Goal 4 – ensuring inclusive and equitable quality education, as well as promoting lifelong learning opportunities for all.
            </p>
            <p>
              The institution’s inception began with a modest beginning of four pupils: two boys and two girls. The initial team comprised an administrator named Vida Akakpo and a teacher named Charity Awuah.
            </p>
            <p>
              As time progressed, Martha and Miriam joined the school, contributing their expertise as a teacher and a cook, respectively. The dedication of the staff was truly commendable, as they actively promoted the school through door-to-door referrals during breaks. Additionally, a personal connection with a local bread seller proved beneficial, as she assisted in marketing the school by distributing its brochures to her customers during business hours.
            </p>
          </div>

          <div class="lg:col-span-5 space-y-4 text-sm sm:text-base text-emerald-950/80 leading-relaxed">
            <p>
              The inaugural group of pupils encompassed a diverse mix, including one of the founder’s nephews, two children of a tenant residing in the founder’s mother’s house, and a child from a neighboring family, Mr. Frank, who eagerly approached the founder and expressed his desire for his son, Kweku, to be among the pioneers of this remarkable institution. We remember Mr. Frank’s soul with respect and honor.
            </p>
            <p>
              The inception story of the school is intriguing. The concept of establishing the school arose during a conversation between the founder and his late mother, Madam Elizabeth Mortey. During this conversation, she encouraged the founder, saying, “Alex, you have a passion for education; consider creating your own school.”
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Our Philosophy / Vision / Mission (Dark green band) -->
    <section class="py-16 sm:py-20 bg-[#244229] text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
          <div>
            <h3 class="text-xl font-bold text-white mb-3">Our Philosophy</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              At E-mort School Complex, our philosophy is rooted in the firm belief that education is not just a journey of acquiring knowledge, but a transformative experience that shapes compassionate, confident, and responsible individuals.
            </p>
          </div>

          <div>
            <h3 class="text-xl font-bold text-white mb-3">Emort’s Vision</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              E-Mort School Complex envisions being a trusted hub of educational excellence, nurturing minds and hearts. We aspire to ensure equitable, inclusive, and high-quality education in a secure and serene environment, inspiring holistic growth and lifelong pursuit of excellence.
            </p>
          </div>

          <div>
            <h3 class="text-xl font-bold text-white mb-3">Emort’s Mission</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              At E-Mort School Complex, we are dedicated to providing nurturing education, fostering excellence, and instilling values. Guided by faith, we empower students for a future of limitless possibilities.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Alternating Feature Rows -->
    <section class="py-16 sm:py-24 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-16 sm:space-y-24">
        <!-- Row 1: About Us (Text left, Image right) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-6 space-y-4">
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950">About Us</h2>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              We specialize in offering both preschool and basic education, and we’re proud to be recognized as an emerging educational institution within the Ashaley Botwe and Adenta Housing Down neighbourhoods.
            </p>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              Our distinctive teaching approach consistently produces positive outcomes, reflecting our commitment to learning, excellence, and discipline. Guided by our school motto, “In God we build generation,” we believe that with faith, all possibilities unfold.
            </p>
          </div>
          <div class="lg:col-span-6 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="campusImg" alt="Emort School Complex campus" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>

        <!-- Row 2: Inclusive Education (Image left, Icon + Text right) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-6 order-2 lg:order-1 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="inclusiveImg" alt="Inclusive education at Emort" class="w-full h-full object-cover" />
            </div>
          </div>
          <div class="lg:col-span-6 order-1 lg:order-2 space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-emerald-950/10 text-emerald-950 flex items-center justify-center">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
              </svg>
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950">
              Inclusive Education: E-Mort’s Commitment
            </h2>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              At E-Mort School Complex, we wholeheartedly embrace Sustainable Development Goal #4, which focuses on ensuring inclusive, equitable, and high-quality education for all. Our location within a secluded residential area ensures a serene and distraction-free environment for our students during lesson hours.
            </p>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              We extend our gratitude to our supportive neighbours, whose contributions have been instrumental in establishing the school within the community.
            </p>
          </div>
        </div>

        <!-- Row 3: Empowering Learning Environment (Icon + Text left, Image right) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-6 space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-emerald-950/10 text-emerald-950 flex items-center justify-center">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
              </svg>
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950">
              Empowering Learning Environment
            </h2>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              Safety and security are paramount at our institution. Our preschool students are closely monitored through surveillance cameras, a measure we plan to expand to the primary level in the near future. To enhance convenience and ensure safety, we’ve introduced a flexible school fees payment system, encouraging parents to use electronic methods for settling fees and other payments.
            </p>
            <p class="text-sm sm:text-base text-emerald-950/80 leading-relaxed">
              The well-being of our students is a top priority. We invite you to join us and witness firsthand the exceptional care and attention we provide to our pupils. Our team consists of dedicated and qualified staff members who consistently deliver education with precision and punctuality.
            </p>
          </div>
          <div class="lg:col-span-6 lg:sticky lg:top-24">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="playgroundImg" alt="Safe playground at Emort School Complex" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- History Highlights -->
    <section class="py-16 sm:py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950 mb-8">Key Milestones</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="p-6 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
            <h3 class="text-lg font-bold text-emerald-950 mb-2">Establishment (2018)</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Founded in 2018 with a global education mission aligned with Ghana’s Sustainable Development Goal 4.
            </p>
          </div>
          <div class="p-6 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
            <h3 class="text-lg font-bold text-emerald-950 mb-2">Humble Start &amp; Team</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Began with four pupils, an administrator (Vida Akakpo), and a teacher (Charity Awuah), later expanding with Martha and Miriam, who actively promoted the school.
            </p>
          </div>
          <div class="p-6 rounded-2xl bg-[#f7f6f1] border border-emerald-950/10">
            <h3 class="text-lg font-bold text-emerald-950 mb-2">Inspiration &amp; Tribute</h3>
            <p class="text-sm text-emerald-950/75 leading-relaxed">
              Founded after an inspiring conversation with the late Madam Elizabeth Mortey and dedicated to Mr. Frank, who enrolled his son Kweku as a pioneer.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import slideA from '~/assets/images/IMG-20231005-WA0040-700x660.jpg'
import slideB from '~/assets/images/IMG-20231005-WA0071.jpg'
import slideC from '~/assets/images/IMG-20231020-WA0011.jpg'
import campusImg from '~/assets/images/eY9mXMmYsy7B0ZhVuoqH-vMinynvj65i8NJm6fmWDNs_plaintext_638320920283458961-700x450.jpg'
import inclusiveImg from '~/assets/images/IMG-20231005-WA0133.jpg'
import playgroundImg from '~/assets/images/IMG-20231005-WA0136.jpg'

const aboutSlides = [
  { image: slideA, alt: 'Emort School Complex students' },
  { image: slideB, alt: 'Classroom learning at Emort' },
  { image: slideC, alt: 'Campus activities at Emort' },
]
</script>
