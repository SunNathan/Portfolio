<template>
  <h2>Mes Réalisations</h2>
  <div class="flex space-x-4 my-4 max-lg:flex-col">
    <UiButton
        v-for="filter in filters"
        :key="filter"
        :selected="selectedFilter === filter"
        @click="selectFilter(filter)"
    >
      {{ filter }}
    </UiButton>
  </div>
  <p class="mb-4 text-sm text-gray-600">
    <strong class="font-semibold text-gray-800">Utilisation de l'IA :</strong>
    certaines réalisations sont développées avec l'aide de l'IA. Je conserve un regard sur
    l'architecture technique de l'application et toutes les décisions restent prises par moi,
    mais je délègue l'écriture du code.
  </p>
  <hr class="my-4">
  <div
      class="flex flex-wrap gap-6 justify-center justify-items-center overflow-y-auto h-5/6 pb-8">
    <RealisationsCard :realisation-title="realisation.title" :slug="realisation.slug" :imageSrc="realisation.imageSrc"
                      :ai-tag="realisation.aiTag" v-for="realisation in realisations"/>
  </div>
</template>

<script setup lang="ts">
import {ref} from 'vue'

const filters = ['Voir Tout', 'Etudes', 'Personnelles', 'Professionnelles']
const selectedFilter = ref('Voir Tout')
const realisations = ref()

const fetchRealisations = async () => {
  if (selectedFilter.value === 'Voir Tout') {
    realisations.value = await queryCollection('realisations').all()
  } else {
    const filterTag = selectedFilter.value.toLowerCase()
    realisations.value = await queryCollection('realisations').where('projectTag', '=', filterTag).all()
  }
}
watch(selectedFilter, fetchRealisations)

await fetchRealisations()

const selectFilter = (filter: string) => {
  selectedFilter.value = filter
}

</script>