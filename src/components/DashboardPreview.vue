<script setup lang="ts">
import BrandLogo from './BrandLogo.vue'
import content from '../data/content.json'

// The three dashboard captures share the same browser frame and sidebar.
defineProps<{ src: string; alt: string; height: number }>()
</script>

<template>
  <svg :viewBox="`0 0 560 ${height}`" role="img" :aria-label="alt" color="#09131f">
    <image :href="src" width="560" :height="height" />
    <rect x="220" y="40" width="120" height="14" fill="white" />
    <text x="280" y="50" font-size="9" text-anchor="middle" fill="currentColor">{{ content.brand.name }}</text>
    <rect x="39" y="63" width="42" height="16" fill="white" />
    <BrandLogo x="41" y="66" width="39" height="9" aria-hidden="true" />
  </svg>
</template>
