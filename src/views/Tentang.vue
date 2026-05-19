<script setup>
import HeroSection from '@/components/HeroSection.vue'
import HomecCta from '@/components/HomecCta.vue';
import HomeFeatures from '@/components/HomeFeatures.vue';
</script>

<template>
  <div class="hero">
    <HeroSection />
  </div>
  <div class="features">
    <HomeFeatures />
  </div>
  <div class="cta">
    <HomecCta />
  </div>
</template>