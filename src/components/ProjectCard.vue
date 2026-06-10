<script setup>
const props = defineProps({
  project: {
    type: Object,
    required: true,
  },
  delay: {
    type: Number,
    default: 0,
  },
})
</script>

<template>
  <a
    v-if="project.url"
    :href="project.url"
    target="_blank"
    rel="noopener noreferrer"
    class="project-card block p-6 bg-slate-800/40 border border-slate-700/50 rounded-xl hover:-translate-y-2 transition-all duration-300 group"
    :style="{ animationDelay: `${delay}ms` }"
  >
    <div class="flex items-center justify-between mb-2">
      <h3 class="text-xl font-bold group-hover:text-teal-400">{{ project.title }}</h3>
      <span class="text-teal-300 inline-flex items-center gap-1 text-xs uppercase tracking-wide">
        Open
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="h-4 w-4" fill="currentColor">
          <path d="M14 3h7v7h-2V6.414l-9.293 9.293-1.414-1.414L17.586 5H14V3Zm-4 4v12h12v-8h2v10H8V7h2Z" />
        </svg>
      </span>
    </div>
    <p class="text-slate-400 text-sm mb-4">{{ project.description }}</p>
    <div class="flex flex-wrap gap-2 mt-3">
      <span
        v-for="item in project.tech"
        :key="item"
        class="text-xs uppercase tracking-wide bg-slate-900/80 text-teal-300 px-3 py-1 rounded-full border border-slate-700"
      >
        {{ item }}
      </span>
    </div>
  </a>
  <div
    v-else
    class="project-card p-6 bg-slate-800/40 border border-slate-700/50 rounded-xl hover:-translate-y-2 transition-all duration-300 group"
    :style="{ animationDelay: `${delay}ms` }"
  >
    <h3 class="text-xl font-bold mb-2 group-hover:text-teal-400">{{ project.title }}</h3>
    <p class="text-slate-400 text-sm mb-4">{{ project.description }}</p>
    <div class="flex flex-wrap gap-2 mt-3">
      <span
        v-for="item in project.tech"
        :key="item"
        class="text-xs uppercase tracking-wide bg-slate-900/80 text-teal-300 px-3 py-1 rounded-full border border-slate-700"
      >
        {{ item }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.project-card {
  opacity: 0;
  transform: translateY(18px);
  animation: card-fade-in 0.55s ease forwards;
}

@keyframes card-fade-in {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
