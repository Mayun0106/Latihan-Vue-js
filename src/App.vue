<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
const navLinks = [
  { name: 'Home', to: '/' },
  { name: 'Projects', to: '/projects' },
  { name: 'Contact', to: '/contact' },
]
</script>

<template>
  <div class="min-h-screen bg-slate-900 text-slate-100 font-sans selection:bg-teal-500/30 overflow-x-hidden">
    <header class="sticky top-0 z-20 bg-slate-950/95 backdrop-blur-md border-b border-slate-800">
      <div class="max-w-5xl mx-auto px-6 py-4 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <router-link to="/" class="text-xl font-bold text-white">Portfolio</router-link>
        <nav class="flex flex-wrap gap-2 text-sm">
          <router-link
            v-for="link in navLinks"
            :key="link.to"
            :to="link.to"
            class="px-3 py-2 rounded-md transition"
            :class="route.path === link.to ? 'bg-slate-800 text-teal-300' : 'hover:bg-slate-800'"
          >
            {{ link.name }}
          </router-link>
        </nav>
      </div>
    </header>

    <main class="max-w-5xl mx-auto px-6 py-10">
      <transition name="page-fade" mode="out-in">
        <router-view key="$route.fullPath" />
      </transition>
    </main>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

.page-fade-enter-from,
.page-fade-appear-from {
  opacity: 0;
  transform: translateY(20px);
}

.page-fade-enter-active,
.page-fade-appear-active {
  transition: opacity 0.45s ease, transform 0.45s ease;
}


.page-fade-leave-to {
  opacity: 0;
  transform: translateY(-12px);
}
</style>
