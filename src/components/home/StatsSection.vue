<script setup lang="ts">
interface Stat {
  value: string
  label: string
  color: string
}

const stats: Stat[] = [
  { value: '1.7K+', label: 'Followers Instagram', color: 'text-blue-800' },
  { value: '100%', label: 'Buku Original', color: 'text-orange-600' },
  { value: '5.0⭐', label: 'Rating Tokopedia', color: 'text-green-600' },
  { value: 'Solo', label: 'Surakarta, Jawa Tengah', color: 'text-purple-600' }
]
</script>

<template>
  <section class="py-12 bg-gradient-to-b from-blue-900 to-gray-50">
    <div class="container mx-auto px-6">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
        <div 
          v-for="(stat, index) in stats" 
          :key="index"
          class="bg-white p-6 rounded-xl shadow-lg text-center transform hover:-translate-y-2 transition-all duration-300"
        >
          <div class="text-4xl font-bold mb-2" :class="stat.color">{{ stat.value }}</div>
          <div class="text-gray-600 text-sm">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>
