<template>
  <UiCardContainer>
    <h2 class="mb-2 text-xs font-semibold uppercase tracking-wide text-slate-500">Expériences</h2>
    <div v-for="experience in experiences" :key="experience.id">
      <SidebarExperienceItem
          :title="experience.jobTitle"
          :date-range="experience.dateRange"
          :image-alt="experience.imageAlt"
          :image-src="experience.imageSrc"
          :link-text="experience.linkText"
          :link-url="experience.linkUrl"
      >
        <ContentRenderer :value="experience"/>
      </SidebarExperienceItem>
    </div>
  </UiCardContainer>
</template>

<script setup lang="ts">
const {data: experiences} = await useAsyncData('experiences', () => {
  return queryCollection('experiences').order('order', 'ASC').all()
})
</script>
