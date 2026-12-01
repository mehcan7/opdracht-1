<script setup>
import { onMounted, ref } from 'vue'
import InfoCard from './InfoCard.vue'

const names = ['Hedgehog', 'Red Fox', 'Eastern Gray Squirrel', 'Mole', 'Rabbit', 'European Robin', 'Snail', 'Butterfly']
const animals = ref([])

onMounted(async () => {
  for (const name of names) {
    const response = await fetch('https://api.api-ninjas.com/v1/animals?name=' + name, {
      headers: { 'X-Api-Key': import.meta.env.VITE_API_KEY },
    })
    const data = await response.json()
    animals.value.push(data.find((animal) => animal.name == name))
  }
})
</script>

<template>
  <section id="animals" class="container pb-5">
    <h2 class="visually-hidden">Animals in the garden</h2>
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-3">
      <div class="col" v-for="animal in animals" :key="animal.name">
        <InfoCard :title="animal.name" :description="animal.characteristics.habitat" />
      </div>
    </div>
  </section>
</template>
