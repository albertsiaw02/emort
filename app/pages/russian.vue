<template>
  <div>
    <HeroSlider
      title="Russian Language"
      subtitle="Russian Language Lecturers Visit E-Mort School, Encourage Language Learning & Global Cultural Exchange."
      :custom-slides="russianSlides"
    />

    <!-- Section 1: Lecturers Visit (Text left, Parallax Sharp-Edged Image right) -->
    <section class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 lg:gap-12 items-start">
          <div class="md:col-span-6 space-y-5 text-sm sm:text-base text-emerald-950/80 leading-relaxed">
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950 tracking-tight">
              Russian Language Lecturers Visit E-Mort School, Encourage Language Learning
            </h2>
            <p>
              A delegation of Russian language lecturers from the University of Ghana’s Department of Modern Languages and Yaroslavl State Pedagogical University, accompanied by the Consul of the Russian Embassy in Accra, visited a local school to promote language learning and cultural exchange.
            </p>
            <p>
              The visitors, including Professor Ildiko Csajbok-Twerefou, Dr. Albert Antwi Boasiako, Alexander Yevgenyevich Kuptsov, Artur Vakhitov, Abigail Quayson, and Kravets Valeriia Adreevna, were warmly welcomed with Russian language greetings. The purpose of the visit was to interact with pupils learning Russian and inspire them to continue acquiring a second language in the 21st century.
            </p>
            <p>
              The children impressed the guests with their proficiency in Russian, showcasing their skills through songs, object identification, alphabet recitation, and more. The visitors presented gifts and learning materials to the school to support language instruction. Professor Alexander Preko, founder and director of the school, encouraged the pupils to actively engage in language learning, highlighting its benefits in the modern world. This visit aimed to strengthen cultural ties and promote language education between Ghana and Russia.
            </p>
          </div>

          <!-- Parallax Sharp-Edged Image -->
          <div class="md:col-span-6 md:sticky md:top-24 self-start">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="visitImg" alt="Russian Language Lecturers Visit E-Mort School" class="w-full h-full object-cover object-center" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 2: Russian Language Initiative (Parallax Sharp-Edged Image left, Text right) -->
    <section class="py-16 sm:py-24 bg-[#f7f6f1]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 lg:gap-12 items-start">
          <div class="md:col-span-6 order-2 md:order-1 md:sticky md:top-24 self-start">
            <div class="overflow-hidden shadow-lg aspect-[4/3] bg-emerald-900">
              <img :src="initiativeImg" alt="Russian Language Initiative at Emort" class="w-full h-full object-cover object-center" />
            </div>
          </div>

          <div class="md:col-span-6 order-1 md:order-2 space-y-5 text-sm sm:text-base text-emerald-950/80 leading-relaxed">
            <h2 class="text-2xl sm:text-3xl font-extrabold text-emerald-950 tracking-tight">
              Our Russian Language Initiative
            </h2>
            <p>
              At E-Mort School Complex, our Russian Language Initiative is thoughtfully designed to provide students with a comprehensive and immersive learning experience. Guided by Anastasia Papov, a highly accomplished and enthusiastic Russian instructor, students benefit from her expertise in teaching Russian, enriched by her unique background and experience. Anastasia brings a wealth of knowledge and passion to our program, ensuring that the learning journey is engaging and rewarding.
            </p>
            <p>
              We understand that each student possesses unique qualities, and therefore, we customize our curriculum to cater to individual needs and proficiency levels, whether they are beginners or have prior exposure to Russian. Enrolling in our Russian Initiative enables your child not only to enhance their communication skills in a global context but also to cultivate a deep understanding of the rich Russian culture, promoting tolerance and empathy. Furthermore, the cognitive and problem-solving skills acquired through Russian language acquisition will undoubtedly contribute to their overall academic success.
            </p>
            <p>
              Additionally, proficiency in Russian opens doors to a multitude of global opportunities across various career fields, including international relations, business, and diplomacy, ensuring a bright and expansive future for your child.
            </p>
            <p>
              As we look forward to the future, E-Mort School Complex is excited to expand our language offerings even further. In addition to Russian, we have plans to introduce Spanish and Sign languages, with negotiations currently underway. Join us at E-Mort School Complex, where our Russian Language Initiative empowers students with skills and knowledge that will serve them throughout their lives, enabling them to thrive in an ever-evolving world.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 3: Why Russian? -->
    <section class="py-16 sm:py-24 bg-[#244229] text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-white mb-10">Why Russian?</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Global Significance</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              In today’s interconnected world, fluency in multiple languages is an invaluable asset. Russian, spoken by millions worldwide, not only holds prominence within Russia but also extends its influence across Eastern Europe, Central Asia, and serves as one of the six official languages of the United Nations. Learning Russian equips our students to connect with a multitude of cultures and communities on a global scale.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Cultural Enrichment</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              Russian transcends mere language; it is a gateway to the vibrant and multifaceted cultures of the Russian-speaking world. Through our Russian Initiative, students delve into Russian literature, history, art, music, and traditions, fostering a profound appreciation for this rich tapestry of heritage.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xl font-bold text-lime-400">Intellectual Advancement</h3>
            <p class="text-sm sm:text-base text-white/85 leading-relaxed">
              Research has shown that acquiring a second language enhances cognitive abilities, problem-solving aptitude, and creativity. Our Russian instruction at E-Mort School Complex significantly contributes to the holistic academic growth of our students, enriching their intellectual capacities.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import rSlide1 from '~/assets/images/IMG-russain.webp'
import rSlide2 from '~/assets/images/IMG-russain2.webp'
import rSlide3 from '~/assets/images/IMG-russain3.webp'
import visitImg from '~/assets/images/IMG-russain4.webp'
import initiativeImg from '~/assets/images/IMG-russain5.webp'

const russianSlides = [
  { image: rSlide1, alt: 'Russian Language program at Emort' },
  { image: rSlide2, alt: 'Cultural exchange at Emort School Complex' },
  { image: rSlide3, alt: 'Students learning Russian' },
]
</script>
