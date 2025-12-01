<script setup lang="ts">
interface Category {
  name: string
  description: string
  icon: string
  color: string
  bgGradient: string
}

const categories: Category[] = [
  {
    name: 'Novel & Fiksi',
    description: 'Romance, fantasi, thriller, dan genre lainnya',
    icon: 'M7 8h10M7 12h4m1 8l-4-4H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-3l-4 4z',
    color: 'bg-purple-600',
    bgGradient: 'from-purple-50 to-purple-100'
  },
  {
    name: 'Non-Fiksi',
    description: 'Biografi, self-help, bisnis, dan sejarah',
    icon: 'M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z',
    color: 'bg-blue-600',
    bgGradient: 'from-blue-50 to-blue-100'
  },
  {
    name: 'Komik & Manga',
    description: 'Komik lokal, manga Jepang, dan webtoon',
    icon: 'M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z',
    color: 'bg-orange-600',
    bgGradient: 'from-orange-50 to-orange-100'
  },
  {
    name: 'Buku Langka',
    description: 'Koleksi buku klasik dan edisi terbatas',
    icon: 'M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z',
    color: 'bg-green-600',
    bgGradient: 'from-green-50 to-green-100'
  }
]
</script>

<template>
  <section class="py-20 bg-white" id="produk">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-blue-900 mb-6">
          Kategori Buku
        </h2>
        <p class="text-lg text-gray-600 max-w-2xl mx-auto">
          Temukan berbagai koleksi buku preloved pilihan kami
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div 
          v-for="(category, index) in categories"
          :key="index"
          class="group relative rounded-2xl p-6 hover:shadow-2xl transition-all duration-300 overflow-hidden bg-gradient-to-br"
          :class="category.bgGradient"
        >
          <div class="absolute top-0 right-0 w-32 h-32 rounded-full -mr-16 -mt-16 opacity-20 group-hover:scale-150 transition-transform duration-500"
               :class="category.color"></div>
          <div class="relative z-10">
            <div 
              class="w-16 h-16 rounded-xl flex items-center justify-center mb-4 transform group-hover:scale-110 group-hover:rotate-12 transition-all"
              :class="category.color"
            >
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="category.icon"></path>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-blue-900 mb-2">{{ category.name }}</h3>
            <p class="text-gray-600 text-sm mb-4">{{ category.description }}</p>
            <a href="https://www.tokopedia.com/bydisala" target="_blank" rel="noopener" class="inline-flex items-center gap-2 font-semibold hover:gap-3 transition-all"
               :class="`text-${category.color.replace('bg-', '')}`">
              Lihat Koleksi
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
              </svg>
            </a>
          </div>
        </div>
      </div>

      <!-- CTA Banner -->
      <div class="mt-16 bg-gradient-to-r from-blue-600 to-blue-800 rounded-2xl p-8 md:p-12 text-center text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute top-0 left-0 w-64 h-64 bg-orange-400 rounded-full filter blur-3xl"></div>
          <div class="absolute bottom-0 right-0 w-64 h-64 bg-blue-400 rounded-full filter blur-3xl"></div>
        </div>
        <div class="relative z-10">
          <h3 class="text-3xl md:text-4xl font-bold mb-4">Belanja Online Sekarang!</h3>
          <p class="text-blue-100 mb-8 max-w-2xl mx-auto">
            Kunjungi toko online kami di Tokopedia atau Shopee untuk melihat koleksi lengkap dan update produk terbaru.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a
              href="https://www.tokopedia.com/bydisala"
              target="_blank"
              rel="noopener"
              class="inline-flex items-center gap-3 px-8 py-4 bg-white text-blue-800 font-bold rounded-xl hover:bg-green-500 hover:text-white transition-all duration-300 hover:scale-105 transform"
            >
              <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z"/>
              </svg>
              Belanja di Tokopedia
            </a>
            <a
              href="http://s.shopee.co.id/8fFMHZVTte"
              target="_blank"
              rel="noopener"
              class="inline-flex items-center gap-3 px-8 py-4 bg-orange-500 text-white font-bold rounded-xl hover:bg-orange-600 transition-all duration-300 hover:scale-105 transform"
            >
              <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z"/>
              </svg>
              Belanja di Shopee
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
