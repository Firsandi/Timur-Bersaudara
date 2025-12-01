<script setup lang="ts">
interface Feature {
  icon: string
  title: string
  description: string
  gradient: string
}

const features: Feature[] = [
  {
    icon: 'M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z',
    title: '100% Original',
    description: 'Semua buku yang kami jual dijamin original, bukan bajakan. Kualitas terjamin untuk koleksi Anda.',
    gradient: 'from-blue-600 to-blue-800'
  },
  {
    icon: 'M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z',
    title: 'Harga Terjangkau',
    description: 'Buku preloved dengan kondisi baik dan harga yang ramah di kantong para bibliophiles.',
    gradient: 'from-orange-500 to-orange-700'
  },
  {
    icon: 'M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z',
    title: 'Koleksi Berkualitas',
    description: 'Berbagai genre buku dari novel, fiksi, non-fiksi, hingga buku langka untuk koleksi pribadi.',
    gradient: 'from-green-600 to-green-800'
  }
]
</script>

<template>
  <section class="py-20 bg-gray-50" id="tentang">
    <div class="container mx-auto px-6">
      <div class="max-w-4xl mx-auto text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-blue-900 mb-6">
          Tentang Kami
        </h2>
        <p class="text-lg text-gray-700 leading-relaxed">
          Toko Buku Timur Bersaudara adalah toko buku preloved yang dikelola oleh By Disala, berlokasi di Kota Surakarta (Solo), Jawa Tengah. 
          Kami menyediakan berbagai koleksi buku bekas berkualitas untuk para pecinta literasi. 
          Semua buku yang kami jual adalah buku original, bukan bajakan.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div 
          v-for="(feature, index) in features"
          :key="index"
          class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 group"
        >
          <div 
            class="w-16 h-16 rounded-xl flex items-center justify-center mb-6 transform group-hover:scale-110 group-hover:rotate-3 transition-transform bg-gradient-to-br"
            :class="feature.gradient"
          >
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="feature.icon"></path>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-blue-900 mb-3">{{ feature.title }}</h3>
          <p class="text-gray-600">{{ feature.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
