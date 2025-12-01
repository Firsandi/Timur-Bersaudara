<script setup lang="ts">
interface Testimonial {
  name: string
  role: string
  avatar: string
  rating: number
  comment: string
  color: string
}

const testimonials: Testimonial[] = [
  {
    name: 'Ayu Lestari',
    role: 'Pembeli Tokopedia',
    avatar: 'A',
    rating: 5,
    comment: 'Bukunya original semua dan kondisinya masih bagus. Harga juga lebih murah dari beli buku baru. Puas banget!',
    color: 'bg-blue-600'
  },
  {
    name: 'Rizky Pratama',
    role: 'Pembeli Shopee',
    avatar: 'R',
    rating: 5,
    comment: 'Koleksi bukunya bagus-bagus. Cocok banget buat pecinta buku yang cari preloved. Fast response juga!',
    color: 'bg-orange-600'
  },
  {
    name: 'Dina Safitri',
    role: 'Bibliophile',
    avatar: 'D',
    rating: 5,
    comment: 'Terpercaya! Buku yang dikirim sesuai deskripsi. Packing rapi dan aman. Recommended seller!',
    color: 'bg-green-600'
  }
]
</script>

<template>
  <section class="py-20 bg-gradient-to-b from-gray-50 to-white">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-blue-900 mb-6">
          Apa Kata Mereka?
        </h2>
        <p class="text-lg text-gray-600">Testimoni dari pelanggan setia kami</p>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div 
          v-for="(testimonial, index) in testimonials"
          :key="index"
          class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300"
        >
          <div class="flex items-center gap-2 mb-4">
            <svg v-for="n in testimonial.rating" :key="n" class="w-5 h-5 text-yellow-400" fill="currentColor" viewBox="0 0 20 20">
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path>
            </svg>
          </div>
          <p class="text-gray-600 mb-6 italic">
            "{{ testimonial.comment }}"
          </p>
          <div class="flex items-center gap-3">
            <div 
              class="w-12 h-12 rounded-full flex items-center justify-center text-white font-bold"
              :class="testimonial.color"
            >
              {{ testimonial.avatar }}
            </div>
            <div>
              <div class="font-semibold text-blue-900">{{ testimonial.name }}</div>
              <div class="text-sm text-gray-500">{{ testimonial.role }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
