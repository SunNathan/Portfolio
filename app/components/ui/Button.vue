<template>
  <button
      :class="[
      'px-4 py-2 rounded-full text-sm font-medium transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-[#8882FF] focus-visible:ring-offset-2',
      selected
        ? 'bg-gradient-to-b from-[#908aff] to-[#7169f5] text-white shadow-sm hover:from-[#8882FF] hover:to-[#655de0]'
        : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
    ]"
      @click="handleClick"
  >
    <slot></slot>
  </button>
</template>

<script setup lang="ts">
const props = defineProps({
  selected: Boolean
})

const emit = defineEmits(['click'])

const handleClick = () => {
  emit('click')
}
</script>
