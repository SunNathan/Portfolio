<template>
  <div class="flex items-start justify-between gap-3 border-b border-slate-100 py-3 last:border-0">
    <div class="flex min-w-0 items-start gap-3">
      <NuxtImg :src="imageSrc" :alt="imageAlt" class="mt-0.5 size-9 shrink-0 rounded-lg bg-white object-contain"/>
      <div class="flex min-w-0 flex-col">
        <h3 class="text-sm font-medium leading-snug text-slate-800">{{ title }}</h3>
        <p class="mt-0.5 text-xs font-light text-slate-500">
          {{ dateRange }} •
          <NuxtLink :to="linkUrl" class="text-[#7169f5] hover:underline" target="_blank">
            {{ linkText }}
            <Icon name="ri:external-link-line" class="inline"/>
          </NuxtLink>
        </p>
      </div>
    </div>
    <button
        type="button"
        class="flex shrink-0 items-center justify-center rounded-full bg-slate-100 p-1 text-slate-500 transition hover:bg-slate-200 hover:text-slate-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF]"
        :aria-label="showText ? 'Masquer les détails de l’expérience' : 'Afficher les détails de l’expérience'"
        :aria-expanded="showText"
        @click="showText = !showText"
    >
      <Icon :name="showText ? 'ri:arrow-up-s-line' : 'ri:arrow-down-s-line'" size="22"/>
    </button>
  </div>
  <div v-show="showText" class="experience-content pb-3">
    <slot></slot>
  </div>
</template>

<script setup lang="ts">
import {ref} from 'vue'

const props = defineProps({
  imageSrc: String,
  imageAlt: String,
  title: String,
  dateRange: String,
  linkUrl: String,
  linkText: String,
})

const showText = ref(false)
</script>
