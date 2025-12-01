<script setup lang="ts">
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
import HeroSection from './components/home/HeroSection.vue'
import StatsSection from './components/home/StatsSection.vue'
import AboutSection from './components/home/AboutSection.vue'
import ProductsSection from './components/home/ProductsSection.vue'
import TestimonialsSection from './components/home/TestimonialSection.vue'
import ContactSection from './components/home/ContactSection.vue'
</script>

<template>
  <div>
    <Navbar />
    <HeroSection />
    <StatsSection />
    <AboutSection />
    <ProductsSection />
    <TestimonialsSection />
    <ContactSection />
    <Footer />
  </div>
</template>
