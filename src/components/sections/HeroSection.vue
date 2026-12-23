<script setup lang="ts">
import { ref } from 'vue'
import content from '../../data/content.json'
import BrandLogo from '../BrandLogo.vue'
import headerPhoto from '../../assets/header2.webp'
import VariableProximity from '../VariableProximity.vue'

const { hero } = content
const heroProximityRef = ref<HTMLElement | null>(null)
</script>

<template>
  <section class="hero" id="top">
    <div class="hero-photo" aria-hidden="true">
      <div class="hero-frame">
        <img :src="headerPhoto" width="1376" height="768" fetchpriority="high" alt="" />
        <!-- Keep the phone screen aligned with the original photo as the hero crops. -->
        <svg viewBox="0 0 1376 768">
          <rect x="463" y="404" width="90" height="21" rx="4" fill="#237ce5" />
          <BrandLogo mark-only x="492" y="359" width="32" height="32" opacity=".8" />
        </svg>
      </div>
    </div>
    <div class="hero-text">
      <h1 class="hero-title" ref="heroProximityRef">
        <span class="hero-split">
          <VariableProximity :label="hero.lines[0]" :container-ref="heroProximityRef" :radius="110" falloff="gaussian" :smoothing="0.25" :scale="1.03" :lift="0.04" from-font-variation-settings="'wght' 400, 'opsz' 14" to-font-variation-settings="'wght' 900, 'opsz' 60" />
        </span>
        <span class="hero-split hero-split-accent">
          <VariableProximity :label="hero.lines[1]" :container-ref="heroProximityRef" :radius="110" falloff="gaussian" :smoothing="0.25" :scale="1.03" :lift="0.04" :from-color="hero.accentColor" to-color="#ffffff" from-font-variation-settings="'wght' 400, 'opsz' 14" to-font-variation-settings="'wght' 900, 'opsz' 60" />
        </span>
      </h1>
      <div class="hero-actions">
        <a class="hero-pill-btn hero-pill-light" :href="hero.primaryCtaHref">{{ hero.primaryCta }}</a>
        <a class="hero-pill-btn hero-pill-dark" :href="hero.secondaryCtaHref">
          <span>{{ hero.secondaryCta }}</span>
          <svg class="hero-btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 5v14" />
            <path d="m19 12-7 7-7-7" />
          </svg>
        </a>
      </div>
    </div>
    <div class="hero-corner" aria-hidden="true">
      <BrandLogo />
    </div>
  </section>
</template>
