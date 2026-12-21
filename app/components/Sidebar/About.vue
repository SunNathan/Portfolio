<template>
  <UiCardContainer>
    <div>
      <h2 class="mb-3 text-xs font-semibold uppercase tracking-wide text-slate-500">Profil</h2>
      <ul class="flex list-none flex-wrap gap-2 p-0">
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Autonome</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Motivé</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">À l'écoute et attentif aux besoins des utilisateurs</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Rigoureux</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Curieux</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Passionné</li>
      </ul>
    </div>

    <div class="mt-6">
      <h2 class="mb-2 text-xs font-semibold uppercase tracking-wide text-slate-500">Contacts</h2>
      <NuxtLink
          to="https://github.com/SunNathan"
          target="_blank"
          class="flex items-center gap-2 rounded-lg px-2 py-1.5 text-sm text-slate-700 no-underline transition hover:bg-slate-50"
      >
        <Icon name="ri:github-fill" size="22" class="text-slate-800"/>
        sunnathan
        <Icon name="ri:external-link-line" class="text-slate-400"/>
      </NuxtLink>
      <NuxtLink
          to="https://www.linkedin.com/in/nathan-fougeray-a95966264/"
          target="_blank"
          class="flex items-center gap-2 rounded-lg px-2 py-1.5 text-sm text-slate-700 no-underline transition hover:bg-slate-50"
      >
        <Icon name="ri:linkedin-box-fill" size="22" class="text-slate-800"/>
        Nathan FOUGERAY
        <Icon name="ri:external-link-line" class="text-slate-400"/>
      </NuxtLink>
    </div>

    <div class="mt-6">
      <h2 class="mb-3 text-xs font-semibold uppercase tracking-wide text-slate-500">Centres d’intérêt</h2>
      <ul class="flex list-none flex-wrap gap-2 p-0">
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Électronique (conception, réparation)</li>
        <li class="mb-0 rounded-full bg-[#EEF0F2] px-3 py-1 text-xs text-slate-600">Impression 3D</li>
      </ul>
    </div>
  </UiCardContainer>
</template>
<script setup lang="ts">
</script>
