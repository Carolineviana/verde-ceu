<template>
  <div id="app">
    <Header />
    <HeroSection />
    <HistorySection />
    <ServicesSection />
    <MissionSection />
    <Footer />
  </div>
</template>

<script setup lang="ts">
import Header from './components/Header.vue'
import HeroSection from './components/HeroSection.vue'
import HistorySection from './components/HistorySection.vue'
import ServicesSection from './components/ServicesSection.vue'
import MissionSection from './components/MissionSection.vue'
import Footer from './components/Footer.vue'
</script>

<style scoped>
#app {
  min-height: 100vh;
}
</style>
