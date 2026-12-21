<template>
  <div class="flex h-screen bg-[#EEF0F2] max-md:mb-16">
    <div
        class="w-full overflow-y-auto overflow-x-hidden transition-all duration-300 md:w-[380px] md:shrink-0 xl:w-[420px]"
        :class="{
          'max-md:w-screen max-md:left-0 max-md:top-0': isSidebarVisible,
          'max-md:w-0 max-md:hidden': !isSidebarVisible,
        }"
    >
      <Sidebar/>
    </div>
    <main
        class="m-4 min-w-0 flex-1 overflow-y-auto rounded-2xl border border-white bg-white p-5 pb-20 shadow-sm md:p-7"
        :class="{'max-md:hidden': isSidebarVisible}"
    >
      <slot/>
    </main>
    <div class="fixed bottom-0 left-0 z-30 flex h-16 w-screen items-center justify-center backdrop-blur-sm md:hidden">
      <UiButton @click="toggleSidebar" class="text-white" :selected="true">
        {{ isSidebarVisible ? 'Mes réalisations' : 'Mon profil' }}
      </UiButton>
    </div>
  </div>
</template>

<script setup lang="ts">
import {ref} from 'vue'

const isSidebarVisible = ref(false)
const toggleSidebar = () => {
  isSidebarVisible.value = !isSidebarVisible.value
}
</script>
