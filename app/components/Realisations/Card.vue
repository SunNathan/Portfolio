<template>
  <NuxtLink :to="slug" class="group block focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF] focus-visible:ring-offset-2 rounded-2xl">
    <article
        class="relative h-60 w-full overflow-hidden rounded-2xl border border-slate-200/80 bg-slate-100 shadow-sm transition-all duration-300 group-hover:-translate-y-1 group-hover:shadow-xl">
      <NuxtImg
          :src="imageSrc"
          :alt="realisationTitle"
          class="absolute inset-0 h-full w-full object-cover object-top transition-transform duration-500 group-hover:scale-[1.04]"
      />
      <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-slate-950/75 via-slate-950/10 to-transparent"/>
      <div class="absolute left-3 top-3 flex flex-wrap gap-2">
        <span class="rounded-full bg-white/90 px-2.5 py-1 text-[11px] font-medium text-slate-700 shadow-sm backdrop-blur">
          {{ categoryLabel }}
        </span>
      </div>
      <span
          class="absolute right-3 top-3 rounded-full px-2.5 py-1 text-[11px] font-semibold shadow-sm"
          :class="aiTag === 'oui' ? 'bg-emerald-100 text-emerald-800' : 'bg-white/90 text-slate-600 backdrop-blur'">
        {{ aiTag === 'oui' ? 'Avec IA' : 'Sans IA' }}
      </span>
      <div class="absolute inset-x-0 bottom-0 p-4">
        <h3 class="text-base font-medium text-white drop-shadow-sm">{{ realisationTitle }}</h3>
      </div>
    </article>
  </NuxtLink>
</template>

<script setup lang="ts">
import {computed} from 'vue'

const props = defineProps({
  realisationTitle: String,
  slug: String,
  imageSrc: String,
  projectTag: String,
  aiTag: String,
})

const categoryLabels: Record<string, string> = {
  etudes: 'Études',
  personnelles: 'Personnelles',
  professionnelles: 'Professionnelles',
}

const categoryLabel = computed(() => categoryLabels[props.projectTag ?? ''] ?? props.projectTag ?? '')
</script>
