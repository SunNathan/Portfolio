<template>
  <section
      class="space-y-4"
      aria-roledescription="carrousel"
      :aria-label="title ? `Galerie du projet ${title}` : 'Galerie d’images'"
  >
    <div
        v-if="activeImage"
        class="relative overflow-hidden rounded-2xl border border-slate-200 bg-[#F6F7F9] shadow-sm focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF] focus-visible:ring-offset-2"
        tabindex="0"
        @keydown.left.prevent="prev"
        @keydown.right.prevent="next"
        @touchstart.passive="onTouchStart"
        @touchend.passive="onTouchEnd"
    >
      <div class="flex h-[320px] items-center justify-center p-4 sm:h-[420px] sm:p-6 lg:h-[500px]">
        <button
            type="button"
            class="flex h-full w-full cursor-zoom-in items-center justify-center focus:outline-none"
            :aria-label="`Agrandir l’image : ${activeImage.caption || activeImage.alt}`"
            @click="openLightbox"
        >
          <NuxtImg
              :src="activeImage.src"
              :alt="activeImage.alt"
              class="max-h-full max-w-full rounded-lg object-contain shadow-sm"
          />
        </button>
      </div>

      <span
          v-if="images.length > 1"
          class="pointer-events-none absolute right-3 top-3 rounded-full bg-slate-900/70 px-2.5 py-1 text-xs font-medium text-white backdrop-blur"
          aria-live="polite"
      >
        {{ current + 1 }} / {{ images.length }}
      </span>

      <button
          v-if="images.length > 1"
          type="button"
          class="absolute left-3 top-1/2 flex h-10 w-10 -translate-y-1/2 items-center justify-center rounded-full border border-slate-200 bg-white/90 text-slate-700 shadow-sm backdrop-blur transition hover:bg-white hover:text-[#7169f5] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF]"
          aria-label="Image précédente"
          @click="prev"
      >
        <Icon name="ri:arrow-left-s-line" size="24"/>
      </button>

      <button
          v-if="images.length > 1"
          type="button"
          class="absolute right-3 top-1/2 flex h-10 w-10 -translate-y-1/2 items-center justify-center rounded-full border border-slate-200 bg-white/90 text-slate-700 shadow-sm backdrop-blur transition hover:bg-white hover:text-[#7169f5] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF]"
          aria-label="Image suivante"
          @click="next"
      >
        <Icon name="ri:arrow-right-s-line" size="24"/>
      </button>
    </div>

    <p v-if="activeImage?.caption" class="text-center text-sm text-slate-500">
      {{ activeImage.caption }}
    </p>

    <div
        v-if="images.length > 1"
        class="flex gap-2 overflow-x-auto pb-1"
        role="group"
        aria-label="Miniatures de la galerie"
    >
      <button
          v-for="(image, index) in images"
          :key="image.src"
          type="button"
          class="shrink-0 rounded-xl border-2 bg-white p-1 transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF] focus-visible:ring-offset-1"
          :class="index === current ? 'border-[#8882FF]' : 'border-transparent opacity-70 hover:opacity-100'"
          :aria-label="`Afficher l’image ${index + 1} : ${image.caption || image.alt}`"
          :aria-current="index === current ? 'true' : undefined"
          @click="goTo(index)"
      >
        <NuxtImg
            :src="image.src"
            :alt="image.alt"
            class="h-14 w-20 rounded-lg bg-slate-100 object-contain sm:h-16 sm:w-24"
            loading="lazy"
        />
      </button>
    </div>
  </section>

  <Teleport to="body">
    <div
        v-if="isLightboxOpen && activeImage"
        class="fixed inset-0 z-[100] flex flex-col bg-slate-950/95 backdrop-blur-sm"
        role="dialog"
        aria-modal="true"
        :aria-label="title ? `Aperçu plein écran : ${title}` : 'Aperçu plein écran'"
        @click.self="closeLightbox"
    >
      <div class="flex items-center justify-between px-4 py-3 text-white sm:px-6">
        <span class="text-sm font-medium text-white/80" aria-live="polite">
          {{ current + 1 }} / {{ images.length }}
        </span>
        <button
            type="button"
            class="flex h-10 w-10 items-center justify-center rounded-full bg-white/10 text-white transition hover:bg-white/20 focus:outline-none focus-visible:ring-2 focus-visible:ring-white"
            aria-label="Fermer l’aperçu"
            @click="closeLightbox"
        >
          <Icon name="ri:close-line" size="26"/>
        </button>
      </div>

      <div
          class="relative flex min-h-0 flex-1 items-center justify-center px-4 pb-4 sm:px-16"
          @click.self="closeLightbox"
          @touchstart.passive="onTouchStart"
          @touchend.passive="onTouchEnd"
      >
        <button
            v-if="images.length > 1"
            type="button"
            class="absolute left-3 top-1/2 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/10 text-white transition hover:bg-white/20 focus:outline-none focus-visible:ring-2 focus-visible:ring-white sm:left-5"
            aria-label="Image précédente"
            @click="prev"
        >
          <Icon name="ri:arrow-left-s-line" size="28"/>
        </button>

        <NuxtImg
            :src="activeImage.src"
            :alt="activeImage.alt"
            class="max-h-full max-w-full rounded-lg object-contain shadow-2xl"
        />

        <button
            v-if="images.length > 1"
            type="button"
            class="absolute right-3 top-1/2 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/10 text-white transition hover:bg-white/20 focus:outline-none focus-visible:ring-2 focus-visible:ring-white sm:right-5"
            aria-label="Image suivante"
            @click="next"
        >
          <Icon name="ri:arrow-right-s-line" size="28"/>
        </button>
      </div>

      <p v-if="activeImage.caption" class="px-4 pb-5 text-center text-sm text-white/75">
        {{ activeImage.caption }}
      </p>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import {computed, onBeforeUnmount, onMounted, ref, watch} from 'vue'

interface GalleryImage {
  src: string
  alt: string
  caption?: string
}

const props = defineProps<{
  images: GalleryImage[]
  title?: string
}>()

const current = ref(0)
const isLightboxOpen = ref(false)
const touchStartX = ref<number | null>(null)

const activeImage = computed(() => props.images[current.value])

const goTo = (index: number) => {
  if (!props.images.length) {
    return
  }
  const total = props.images.length
  current.value = (index + total) % total
}

const next = () => goTo(current.value + 1)
const prev = () => goTo(current.value - 1)

const openLightbox = () => {
  isLightboxOpen.value = true
}

const closeLightbox = () => {
  isLightboxOpen.value = false
}

const onTouchStart = (event: TouchEvent) => {
  touchStartX.value = event.changedTouches[0]?.clientX ?? null
}

const onTouchEnd = (event: TouchEvent) => {
  if (touchStartX.value === null || props.images.length < 2) {
    touchStartX.value = null
    return
  }
  const endX = event.changedTouches[0]?.clientX ?? touchStartX.value
  const delta = endX - touchStartX.value
  touchStartX.value = null
  if (Math.abs(delta) < 50) {
    return
  }
  if (delta > 0) {
    prev()
  } else {
    next()
  }
}

const onKeydown = (event: KeyboardEvent) => {
  if (!isLightboxOpen.value) {
    return
  }
  if (event.key === 'Escape') {
    closeLightbox()
  } else if (event.key === 'ArrowLeft') {
    prev()
  } else if (event.key === 'ArrowRight') {
    next()
  }
}

watch(isLightboxOpen, (isOpen) => {
  if (!import.meta.client) {
    return
  }
  document.body.style.overflow = isOpen ? 'hidden' : ''
})

onMounted(() => {
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  if (import.meta.client) {
    document.body.style.overflow = ''
  }
})
</script>
