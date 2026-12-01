<script setup>
defineProps(['title', 'description'])
</script>

<template>
  <article class="card h-100">
    <div class="card-body">
      <h3 class="h5">{{ title }}</h3>
      <p class="mb-0">{{ description }}</p>
    </div>
  </article>
</template>
