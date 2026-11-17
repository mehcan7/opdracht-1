<script setup>
import { onMounted, ref } from 'vue'
import CategoryCard from './CategoryCard.vue'

const categories = ref([])

onMounted(async () => {
  const response = await fetch('categories.json')
  categories.value = await response.json()
})
</script>

<template>
  <section class="container pb-5">
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-3">
      <div class="col" v-for="category in categories" :key="category.id">
        <CategoryCard :title="category.title" :description="category.description" />
      </div>
    </div>
  </section>
</template>
