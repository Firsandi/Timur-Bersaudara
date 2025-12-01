<script setup lang="ts">
interface SocialLink {
  name: string
  url: string
  username: string
  subtitle: string
  icon: string
  gradient: string
  iconBg: string
}

const socialLinks: SocialLink[] = [
  {
    name: 'Instagram',
    url: 'https://www.instagram.com/tokobukudisala?utm_source=ig_web_button_share_sheet&igsh=ZDNlZDc0MzIxNw==',
    username: '@tokobukudisala',
    subtitle: '1.7K+ Followers',
    icon: 'M7.75 2h8.5A5.75 5.75 0 0 1 22 7.75v8.5A5.75 5.75 0 0 1 16.25 22h-8.5A5.75 5.75 0 0 1 2 16.25v-8.5A5.75 5.75 0 0 1 7.75 2zm0 1.5A4.25 4.25 0 0 0 3.5 7.75v8.5A4.25 4.25 0 0 0 7.75 20.5h8.5a4.25 4.25 0 0 0 4.25-4.25v-8.5A4.25 4.25 0 0 0 16.25 3.5h-8.5zM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10zm0 1.5a3.5 3.5 0 1 0 0 7 3.5 3.5 0 0 0 0-7zm5.25-.75a.75.75 0 1 1 0 1.5.75.75 0 0 1 0-1.5z',
    gradient: 'from-purple-50 to-pink-50 hover:from-purple-100 hover:to-pink-100',
    iconBg: 'from-purple-600 to-pink-600'
  },
  {
    name: 'Tokopedia',
    url: 'https://www.tokopedia.com/bydisala',
    username: 'By Disala',
    subtitle: 'Rating 5.0 ⭐',
    icon: 'M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z',
    gradient: 'from-green-50 to-green-100 hover:from-green-100 hover:to-green-200',
    iconBg: 'bg-green-600'
  },
  {
    name: 'Shopee',
    url: 'http://s.shopee.co.id/8fFMHZVTte',
    username: 'Toko Buku Disala',
    subtitle: 'Belanja Sekarang',
    icon: 'M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z',
    gradient: 'from-orange-50 to-orange-100 hover:from-orange-100 hover:to-orange-200',
    iconBg: 'bg-orange-600'
  }
]
</script>

<template>
  <section class="py-20 bg-white" id="kontak">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-blue-900 mb-6">
          Hubungi Kami
        </h2>
        <p class="text-lg text-gray-600">Follow sosial media dan belanja online di marketplace kami</p>
      </div>

      <div class="max-w-4xl mx-auto">
        <div class="grid md:grid-cols-3 gap-6">
          <a
            v-for="(link, index) in socialLinks"
            :key="index"
            :href="link.url"
            target="_blank"
            rel="noopener"
            class="p-8 rounded-2xl transition-all duration-300 hover:shadow-xl group bg-gradient-to-br"
            :class="link.gradient"
          >
            <div class="flex flex-col items-center text-center">
              <div 
                class="w-16 h-16 rounded-xl flex items-center justify-center mb-4 transform group-hover:scale-110 group-hover:rotate-3 transition-transform bg-gradient-to-br"
                :class="link.iconBg"
              >
                <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
                  <path :d="link.icon"/>
                </svg>
              </div>
              <h3 class="font-bold text-blue-900 mb-2">{{ link.name }}</h3>
              <p class="font-semibold" :class="link.name === 'Instagram' ? 'text-purple-600' : link.name === 'Tokopedia' ? 'text-green-600' : 'text-orange-600'">
                {{ link.username }}
              </p>
              <p class="text-sm text-gray-500 mt-2">{{ link.subtitle }}</p>
            </div>
          </a>
        </div>

        <!-- Lokasi -->
        <div class="mt-12 bg-gradient-to-br from-blue-50 to-blue-100 p-8 rounded-2xl text-center">
          <div class="flex items-center justify-center gap-2 mb-4">
            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
            </svg>
            <h3 class="text-xl font-bold text-blue-900">Lokasi Toko</h3>
          </div>
          <p class="text-gray-700 text-lg">
            Kota Surakarta (Solo), Jawa Tengah
          </p>
          <p class="text-gray-600 mt-2">
            Untuk info lebih lanjut, hubungi kami via Instagram atau marketplace
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
