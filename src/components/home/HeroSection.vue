<script setup lang="ts">
// Hero section component
</script>

<template>
  <section class="relative bg-gradient-to-br from-blue-900 via-blue-800 to-blue-900 text-white py-20 md:py-32 overflow-hidden mt-20">
    <!-- Decorative elements -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-20 left-10 w-64 h-64 bg-orange-400 rounded-full filter blur-3xl animate-pulse-slow"></div>
      <div class="absolute bottom-20 right-10 w-96 h-96 bg-blue-400 rounded-full filter blur-3xl animate-pulse-slow delay-1000"></div>
    </div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="flex flex-col md:flex-row items-center gap-12">
        <!-- Left: Text Content -->
        <div class="flex-1 text-center md:text-left">
          <div class="inline-block mb-6 px-4 py-2 bg-orange-500/20 backdrop-blur-sm rounded-full border border-orange-400/30">
            <span class="text-orange-300 font-semibold">📚 Preloved Books for Bibliophiles</span>
          </div>
          
          <h1 class="text-4xl md:text-6xl font-bold mb-6 leading-tight">
            Toko Buku <br/>
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-orange-400 to-yellow-300">
              Timur Bersaudara
            </span>
          </h1>
          
          <p class="text-lg md:text-xl text-blue-100 mb-4">
            Hanya menjual buku original. Temukan berbagai koleksi buku preloved berkualitas dengan harga terjangkau.
          </p>
          <p class="text-base text-blue-200 mb-8">
            📍 Solo, Jawa Tengah | 🛍️ By Disala
          </p>

          <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
            <a
              href="https://www.instagram.com/tokobukudisala?utm_source=ig_web_button_share_sheet&igsh=ZDNlZDc0MzIxNw=="
              target="_blank"
              rel="noopener"
              class="group inline-flex items-center justify-center gap-3 px-8 py-4 bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-700 hover:to-pink-700 rounded-xl font-semibold transition-all duration-300 hover:shadow-xl hover:scale-105 transform"
            >
              <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                <path d="M7.75 2h8.5A5.75 5.75 0 0 1 22 7.75v8.5A5.75 5.75 0 0 1 16.25 22h-8.5A5.75 5.75 0 0 1 2 16.25v-8.5A5.75 5.75 0 0 1 7.75 2zm0 1.5A4.25 4.25 0 0 0 3.5 7.75v8.5A4.25 4.25 0 0 0 7.75 20.5h8.5a4.25 4.25 0 0 0 4.25-4.25v-8.5A4.25 4.25 0 0 0 16.25 3.5h-8.5zM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10zm0 1.5a3.5 3.5 0 1 0 0 7 3.5 3.5 0 0 0 0-7zm5.25-.75a.75.75 0 1 1 0 1.5.75.75 0 0 1 0-1.5z"/>
              </svg>
              Follow Instagram
              <svg class="w-5 h-5 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
              </svg>
            </a>
            
            <a
              href="#produk"
              class="inline-flex items-center justify-center gap-2 px-8 py-4 bg-white/10 backdrop-blur-sm hover:bg-white/20 border border-white/30 rounded-xl font-semibold transition-all duration-300"
            >
              Lihat Koleksi
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
              </svg>
            </a>
          </div>
        </div>

        <!-- Right: Logo -->
        <div class="flex-1 flex justify-center">
          <div class="relative">
            <div class="absolute inset-0 bg-orange-400 rounded-full filter blur-3xl opacity-30 animate-pulse-slow"></div>
            <img 
              src="/logo-toko-buku.png" 
              alt="Toko Buku Timur Bersaudara" 
              class="relative w-64 h-64 md:w-80 md:h-80 object-contain drop-shadow-2xl transform hover:scale-105 transition-transform duration-300"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
