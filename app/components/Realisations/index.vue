<template>
  <div class="mx-auto max-w-6xl">
    <div class="mb-6">
      <h2 class="text-2xl font-semibold tracking-tight text-slate-900">Mes réalisations</h2>
    </div>

    <div class="flex flex-wrap gap-2.5">
      <button
          v-for="filter in filters"
          :key="filter.value"
          type="button"
          class="inline-flex items-center gap-2 rounded-full px-4 py-2 text-sm font-medium transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF] focus-visible:ring-offset-2"
          :class="selectedFilter === filter.value
            ? 'bg-[#8882FF] text-white shadow-sm'
            : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
          @click="selectedFilter = filter.value"
      >
        {{ filter.label }}
        <span
            class="rounded-full px-1.5 py-0.5 text-[11px]"
            :class="selectedFilter === filter.value ? 'bg-white/20 text-white' : 'bg-white text-slate-500'"
        >
          {{ countFor(filter.value) }}
        </span>
      </button>
    </div>

    <p class="mt-5 rounded-xl border border-slate-200 bg-slate-50/80 px-4 py-3 text-sm leading-relaxed text-slate-600">
      <strong class="font-medium text-slate-800">Utilisation de l'IA :</strong>
      certaines réalisations sont développées avec l'aide de l'IA. Je conserve un regard sur
      l'architecture technique de l'application et toutes les décisions restent prises par moi,
      mais je délègue l'écriture du code.
    </p>

    <hr class="my-6 border-slate-200">

    <div class="grid grid-cols-1 gap-6 pb-8 sm:grid-cols-2 2xl:grid-cols-3">
      <RealisationsCard
          v-for="realisation in filteredRealisations"
          :key="realisation.slug"
          :realisation-title="realisation.title"
          :slug="realisation.slug"
          :image-src="realisation.imageSrc"
          :project-tag="realisation.projectTag"
          :ai-tag="realisation.aiTag"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import {computed, ref} from 'vue'

const filters = [
  {label: 'Tout', value: 'all'},
  {label: 'Études', value: 'etudes'},
  {label: 'Personnelles', value: 'personnelles'},
  {label: 'Professionnelles', value: 'professionnelles'},
]

const selectedFilter = ref('all')
const allRealisations = ref<any[]>([])

const fetchRealisations = async () => {
  allRealisations.value = await queryCollection('realisations').all()
}

await fetchRealisations()

const filteredRealisations = computed(() => {
  if (selectedFilter.value === 'all') {
    return allRealisations.value
  }
  return allRealisations.value.filter((realisation) => realisation.projectTag === selectedFilter.value)
})

const countFor = (value: string) => {
  if (value === 'all') {
    return allRealisations.value.length
  }
  return allRealisations.value.filter((realisation) => realisation.projectTag === value).length
}
</script>
