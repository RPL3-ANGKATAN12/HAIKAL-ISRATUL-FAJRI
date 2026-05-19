<!-- components/TechStack.vue -->
<template>
  <section class="bg-slate-50 py-16 dark:bg-slate-950">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      
      <div class="text-center">
        <h2 class="text-3xl font-bold tracking-tight text-slate-900 dark:text-white">Tech Stack & Tools</h2>
        <p class="mt-2 text-sm text-slate-500 dark:text-slate-400">Teknologi yang saya gunakan untuk menghidupkan sebuah aplikasi.</p>
      </div>

      <!-- Grid Stack -->
      <div class="mt-10 grid grid-cols-2 gap-4 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6">
        <div 
          v-for="tech in skills" 
          :key="tech.name"
          class="flex flex-col items-center justify-center rounded-2xl border border-slate-200 bg-white p-5 text-center shadow-sm transition-all hover:-translate-y-1 hover:shadow-md dark:border-slate-800 dark:bg-slate-900"
        >
          <!-- Placeholder lingkaran buat Icon (Bisa lu ganti logo SVG / Image nanti) -->
          <div :class="`flex h-12 w-12 items-center justify-center rounded-xl ${tech.bgColor} text-xl`">
            {{ tech.icon }}
          </div>
          <h3 class="mt-3 text-sm font-semibold text-slate-800 dark:text-slate-200">{{ tech.name }}</h3>
          <span class="mt-1 text-xs text-slate-400 dark:text-slate-500">{{ tech.level }}</span>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const skills = ref([
  { name: 'Vue.js', level: 'Advanced', icon: '🟢', bgColor: 'bg-emerald-50 dark:bg-emerald-950/30' },
  { name: 'Tailwind CSS', level: 'Advanced', icon: '🔹', bgColor: 'bg-sky-50 dark:bg-sky-950/30' },
  { name: 'JavaScript', level: 'Advanced', icon: '💛', bgColor: 'bg-amber-50 dark:bg-amber-950/30' },
  { name: 'TypeScript', level: 'Intermediate', icon: '🔷', bgColor: 'bg-blue-50 dark:bg-blue-950/30' },
  { name: 'Vite', level: 'Advanced', icon: '⚡', bgColor: 'bg-purple-50 dark:bg-purple-950/30' },
  { name: 'Git / GitHub', level: 'Intermediate', icon: '🐙', bgColor: 'bg-slate-100 dark:bg-slate-800' },
])
</script>