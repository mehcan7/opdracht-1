<script setup>
import { onMounted, ref } from 'vue'
import InfoCard from './InfoCard.vue'

const categories = ref([])

onMounted(async () => {
  const response = await fetch('categories.json')
  categories.value = await response.json()
})
</script>

<template>
  <section id="shop" class="container pb-5">
    <h2 class="visually-hidden">Our flowers</h2>
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-3">
      <div class="col" v-for="category in categories" :key="category.id">
        <InfoCard :title="category.title" :description="category.description" />
      </div>
    </div>
  </section>
</template>
