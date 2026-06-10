<script setup>
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import ProjectCard from '../components/ProjectCard.vue'

const projects = ref([
  {
    title: 'Laravel 11 Article Website',
    description: 'Content management platform built to simplify efficient article handling.',
    tech: ['PHP Laravel', 'SQLite', 'Tailwind CSS'],
    url: 'http://localhost:8000',
  },
  {
    title: 'Vue.js Portfolio Website',
    description: 'Responsive portfolio website with modern animations and navigation using Vue Router.',
    tech: ['Vue 3', 'Vite', 'Tailwind CSS'],
    url: '/',
  },
])

const projectsContainer = ref(null)

onMounted(() => {
  const items = projectsContainer.value.querySelectorAll('.stagger-item')
  gsap.from(items, {
    y: 20,
    opacity: 0,
    stagger: 0.1,
    duration: 0.6,
    ease: 'power3.out',
  })
})
</script>

<template>
  <section ref="projectsContainer" class="stagger-fade space-y-8">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
      <div class="stagger-item">
        <h2 class="text-3xl font-bold flex items-center">
          <span class="text-teal-400 font-mono mr-2 text-xl">03.</span> Projects
        </h2>
        <p class="text-slate-400 max-w-2xl mt-3">
          A collection of projects showcasing Vue.js, Tailwind CSS, and modern frontend best practices.
        </p>
      </div>
      <span class="stagger-item text-sm text-slate-500">Total: {{ projects.length }} projects</span>
    </div>

    <div class="grid gap-6 md:grid-cols-2">
      <ProjectCard
        v-for="(project, index) in projects"
        :key="project.title"
        :project="project"
        :delay="index * 100"
      />
    </div>
  </section>
</template>

<style scoped>
.stagger-fade {
  opacity: 0;
  animation: fade-in-up 0.7s ease forwards;
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
