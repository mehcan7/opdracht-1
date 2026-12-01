<script setup>
import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import CategoryList from './components/CategoryList.vue'
import ShopInfo from './components/ShopInfo.vue'
import AnimalHero from './components/AnimalHero.vue'
import AnimalList from './components/AnimalList.vue'
import SiteFooter from './components/SiteFooter.vue'
</script>

<template>
  <SiteHeader />
  <main>
    <HeroSection />
    <CategoryList />
    <ShopInfo />
    <AnimalHero />
    <AnimalList />
  </main>
  <SiteFooter />
</template>
