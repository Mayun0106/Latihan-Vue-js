<script setup>
const props = defineProps({
  label: {
    type: String,
    default: 'Button'
  }
})
</script>

<template>
  <button 
    class="px-[14px] py-[10px] border border-[#333] bg-white text-[#333] font-semibold rounded-[8px] cursor-pointer transition-all duration-300 hover:bg-[#f5f5f5] hover:shadow-md active:scale-95"
  >
    {{ label }}
  </button>
</template>