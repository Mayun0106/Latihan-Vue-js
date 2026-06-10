<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import gsap from 'gsap'
import MainButton from '../components/MainButton.vue'

const name = "Hi, I'm Gung Mayun"
const introduction = ''

const heroContainer = ref(null)
const techCards = ref([])
const setTechCard = (el) => {
  if (el) techCards.value.push(el)
}

const techStacks = ref([
  'PHP',
  'Laravel 11',
  'Vue 3',
  'MySQL',
  'Tailwind CSS',
  'SQLite',
  'Git',
  'COBIT',
])

onMounted(() => {
  const heroItems = heroContainer.value.querySelectorAll('.hero-item')

  gsap.from(heroItems, {
    y: 24,
    opacity: 0,
    stagger: 0.14,
    duration: 0.75,
    ease: 'power3.out',
  })

  gsap.from(techCards.value, {
    y: 20,
    opacity: 0,
    stagger: 0.08,
    duration: 0.55,
    ease: 'power3.out',
    delay: 0.4,
  })
})
</script>

<template>
  <section class="space-y-16">
    <div ref="heroContainer" class="stagger-fade min-h-[60vh] flex flex-col justify-center space-y-6">
      <h1 class="hero-item text-5xl md:text-7xl font-extrabold text-white leading-tight">{{ name }}</h1>
      <h2 class="hero-item text-2xl md:text-4xl font-bold text-slate-400">
        Internship <span class="text-teal-400 font-mono">Fullstack Developer</span>
      </h2>
      <div class="hero-item flex flex-wrap gap-4 pt-6">
        <RouterLink to="/projects" class="cursor-pointer">
          <MainButton label="Check Projects" />
        </RouterLink>
        <RouterLink to="/contact" class="cursor-pointer">
          <MainButton label="Contact Me" />
        </RouterLink>
      </div>
    </div>

    <div class="stagger-fade grid gap-12 md:grid-cols-[1.2fr_0.8fr] items-start">
      <div class="space-y-6">
        <h2 class="text-3xl font-bold border-b border-slate-800 pb-2 flex items-center">
          <span class="text-teal-400 font-mono mr-2 text-xl">01.</span> About Me
        </h2>
        <p class="text-slate-400 leading-relaxed">
          Hi! I’m Anak Agung Ngurah Mayun Partha Sedana, an aspiring Fullstack Developer with a passion for building efficient, responsive, and user-centric web applications.
          
          I am currently focused on mastering modern frameworks like Vue.js for the frontend and exploring backend technologies to deliver seamless, end-to-end digital solutions. I pride myself on being a fast learner who thrives on solving technical challenges through clean, maintainable code. I am eager to contribute to dynamic teams and continuously push the boundaries of what I can create as a developer.
        </p>
      </div>

      <div class="space-y-6">
        <h2 class="text-3xl font-bold border-b border-slate-800 pb-2 flex items-center">
          <span class="text-teal-400 font-mono mr-2 text-xl">02.</span> Tech Stack
        </h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 font-mono text-sm">
          <div
            v-for="skill in techStacks"
            :key="skill"
            ref="setTechCard"
            class="p-3 bg-slate-800/60 border border-slate-700/30 rounded text-teal-300 transition-all duration-300 hover:-translate-y-1 hover:border-teal-400"
          >
            > {{ skill }}
          </div>
        </div>
      </div>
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
