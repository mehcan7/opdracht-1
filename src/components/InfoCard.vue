<script setup>
defineProps(['title', 'description'])
</script>

<template>
  <div class="card h-100">
    <div class="card-body">
      <h5>{{ title }}</h5>
      <p class="mb-0">{{ description }}</p>
    </div>
  </div>
</template>
