<template>
  <article v-if="realisation" class="mx-auto max-w-5xl">
    <NuxtLink to="/" class="inline-block">
      <UiButton :selected="true">
        <span class="inline-flex items-center gap-1.5">
          <Icon name="ri:arrow-left-line" size="18"/>
          Retour
        </span>
      </UiButton>
    </NuxtLink>

    <header class="mt-6 mb-8">
      <div class="flex flex-wrap items-center gap-2">
        <span
            class="rounded-full px-2.5 py-1 text-xs font-medium"
            :class="categoryClasses[realisation.projectTag] ?? 'bg-slate-100 text-slate-700'"
        >
          {{ categoryLabels[realisation.projectTag] ?? realisation.projectTag }}
        </span>
        <span
            class="rounded-full px-2.5 py-1 text-xs font-semibold"
            :class="realisation.aiTag === 'oui' ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-600'"
        >
          {{ realisation.aiTag === 'oui' ? 'Avec IA' : 'Sans IA' }}
        </span>
      </div>

      <h1 class="mt-3 text-3xl font-semibold tracking-tight text-slate-900 md:text-4xl">
        {{ realisation.title }}
      </h1>

      <p
          v-if="realisation.aiTag === 'oui'"
          class="mt-4 rounded-xl border border-emerald-200/80 bg-emerald-50 px-4 py-3 text-sm leading-relaxed text-emerald-900"
      >
        Réalisation développée avec l'aide de l'IA : je conserve un regard sur l'architecture
        technique et toutes les décisions restent prises par moi, mais je délègue l'écriture du code.
      </p>
    </header>

    <div class="realisation-content border-t border-slate-200 pt-6">
      <ContentRenderer :value="realisation"/>
    </div>

    <section v-if="realisation.images?.length" class="mt-10 border-t border-slate-200 pt-8">
      <h2 class="mb-4 text-xl font-semibold tracking-tight text-slate-900">Galerie</h2>
      <ImageCarousel :images="realisation.images" :title="realisation.title"/>
    </section>
  </article>
</template>

<script setup lang="ts">
const route = useRoute()
const {data: realisation} = await useAsyncData('realisation', () => {
  return queryCollection('realisations').where('slug', '=', route.params.slug).first()
})

const categoryLabels: Record<string, string> = {
  etudes: 'Études',
  personnelles: 'Personnelles',
  professionnelles: 'Professionnelles',
}

const categoryClasses: Record<string, string> = {
  etudes: 'bg-sky-100 text-sky-800',
  personnelles: 'bg-amber-100 text-amber-800',
  professionnelles: 'bg-violet-100 text-violet-800',
}
</script>

<style scoped>
.realisation-content :deep(p) {
  @apply mb-4 text-[15px] leading-7 text-slate-600;
}

.realisation-content :deep(p:first-child) {
  @apply mb-6;
}

.realisation-content :deep(p:first-child a) {
  @apply inline-flex items-center gap-2 rounded-full bg-[#EEF0F2] px-4 py-2 text-sm font-medium text-slate-700 no-underline transition-colors hover:bg-[#8882FF] hover:text-white;
}

.realisation-content :deep(h2) {
  @apply mb-3 mt-8 text-lg font-semibold tracking-tight text-slate-900;
}

.realisation-content :deep(h2:first-of-type) {
  @apply mt-0;
}

.realisation-content :deep(ul) {
  @apply mb-6 mt-2 flex list-none flex-wrap gap-2 p-0;
}

.realisation-content :deep(li) {
  @apply mb-0 rounded-full border border-slate-200 bg-slate-50 px-3 py-1 text-sm text-slate-600;
}

.realisation-content :deep(a) {
  @apply text-[#7169f5] underline underline-offset-2 hover:text-[#5b53e0];
}
</style>
