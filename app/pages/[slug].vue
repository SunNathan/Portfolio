<template>
  <div v-if="realisation">
    <NuxtLink to="/">
      <UiButton :selected="true">Retour</UiButton>
    </NuxtLink>
    <div class="flex items-center gap-3 my-2">
      <h1>{{realisation.title}}</h1>
      <span
          class="px-2.5 py-1 text-xs font-semibold rounded-full"
          :class="realisation.aiTag === 'oui' ? 'bg-emerald-100 text-emerald-800' : 'bg-gray-100 text-gray-700'">
        {{ realisation.aiTag === 'oui' ? 'Avec IA' : 'Sans IA' }}
      </span>
    </div>
    <p v-if="realisation.aiTag === 'oui'" class="mb-2 text-sm text-gray-600">
      Réalisation développée avec l'aide de l'IA : je conserve un regard sur l'architecture
      technique et toutes les décisions restent prises par moi, mais je délègue l'écriture du code.
    </p>
    <hr>
    <ContentRenderer :value="realisation" class="my-2"/>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const {data: realisation} = await useAsyncData('realisation', () => {
  return queryCollection('realisations').where('slug', '=', route.params.slug).first()
})
</script>