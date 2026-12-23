<script setup lang="ts">
import content from '../data/content.json'

defineProps<{ markOnly?: boolean }>()
</script>

<template>
  <svg
    :viewBox="markOnly ? '0 0 100 100' : '0 0 530 100'"
    role="img"
    :aria-label="content.brand.name"
    fill="currentColor"
    focusable="false"
  >
    <g fill="var(--brand-mark, #1878ec)">
      <circle cx="35" cy="30" r="16"/>
      <path d="M4 57 Q3 54 8 54 H34 C54 54 63 36 75 14 C82 1 102 11 95 25 Q86 45 63 68 L51 89 Q47 96 39 92 C28 87 9 73 4 57Z"/>
    </g>
    <g v-if="!markOnly" transform="translate(112 14)">
      <path d="M64 14 L53 23 Q47 14 36 14 C23 14 15 23 15 36 C15 49 23 58 36 58 Q47 58 53 49 L64 58 Q54 72 35 72 C14 72 0 57 0 36 C0 15 15 0 36 0 Q54 0 64 14Z"/>
      <path transform="translate(66 18)" fill-rule="evenodd" d="M52 31 H14 C15 38 20 42 28 42 Q37 42 42 36 L51 43 Q43 54 27 54 C10 54 0 43 0 27 C0 11 11 0 27 0 C44 0 54 13 52 31Z M14 22 H39 C38 15 34 11 27 11 C20 11 16 15 14 22Z"/>
      <path d="M125 0 H139 V40 L158 19 H175 L154 42 L176 71 H159 L144 51 L139 56 V71 H125Z"/>
      <path d="M181 71 V2 H198 L218 36 L238 2 H255 V71 H240 V25 L222 55 H214 L196 25 V71Z"/>
      <path fill-rule="evenodd" d="M263 45 C263 29 273 18 287 18 Q297 18 303 25 V19 H317 V71 H303 V65 Q297 72 287 72 C273 72 263 61 263 45Z M277 45 C277 54 282 59 290 59 C298 59 303 54 303 45 C303 37 298 31 290 31 C282 31 277 37 277 45Z"/>
      <path d="M330 6 H344 V19 H358 V31 H344 V52 Q344 61 357 58 L359 70 Q330 78 330 54 V31 H323 V19 H330Z"/>
      <path transform="translate(363 18)" fill-rule="evenodd" d="M52 31 H14 C15 38 20 42 28 42 Q37 42 42 36 L51 43 Q43 54 27 54 C10 54 0 43 0 27 C0 11 11 0 27 0 C44 0 54 13 52 31Z M14 22 H39 C38 15 34 11 27 11 C20 11 16 15 14 22Z"/>
    </g>
  </svg>
</template>
