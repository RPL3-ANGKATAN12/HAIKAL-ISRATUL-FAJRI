<!-- components/ProjectGrid.vue -->
<template>
  <section id="projects" class="bg-white py-16 dark:bg-slate-900">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      
      <div class="flex flex-col items-start justify-between gap-4 border-b border-slate-100 pb-6 sm:flex-row sm:items-end dark:border-slate-800">
        <div>
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 dark:text-white">Featured Projects</h2>
          <p class="mt-2 text-sm text-slate-500 dark:text-slate-400">Koleksi aplikasi mobile yang telah saya rancang dan kembangkan.</p>
        </div>
      </div>

      <!-- Grid Project -->
      <div class="mt-10 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
        <article 
          v-for="project in projects" 
          :key="project.id" 
          class="group overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm transition-all hover:shadow-md dark:border-slate-800 dark:bg-slate-950"
        >
          <!-- Image/Mockup App (Rasio aspek 4:3 cocok buat mobile screenshot + mockup) -->
          <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 dark:bg-slate-900">
            <img 
              :src="project.image" 
              :alt="project.title" 
              class="h-full w-full object-cover object-top transition-transform duration-500 group-hover:scale-105"
            />
            <!-- Badge Platform -->
            <span class="absolute top-3 right-3 rounded-full bg-slate-900/80 px-2.5 py-1 text-xs font-medium text-white backdrop-blur-sm">
              {{ project.platform }}
            </span>
          </div>

          <!-- Konten Project -->
          <div class="p-6">
            <div class="flex flex-wrap gap-2">
              <span 
                v-for="tag in project.tags" 
                :key="tag" 
                class="rounded-md bg-indigo-50 px-2 py-0.5 text-xs font-medium text-indigo-600 dark:bg-indigo-950/50 dark:text-indigo-400"
              >
                {{ tag }}
              </span>
            </div>

            <h3 class="mt-4 text-xl font-bold text-slate-900 dark:text-white group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition-colors">
              {{ project.title }}
            </h3>
            
            <p class="mt-2 line-clamp-2 text-sm text-slate-500 dark:text-slate-400">
              {{ project.description }}
            </p>

            <!-- Link Aksi -->
            <div class="mt-6 flex items-center justify-between border-t border-slate-100 pt-4 dark:border-slate-800">
              <a :href="project.demoUrl" class="inline-flex items-center text-sm font-semibold text-indigo-600 hover:text-indigo-700 dark:text-indigo-400 dark:hover:text-indigo-300">
                Live Preview
                <svg class="ml-1 h-4 w-4" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 6H5.25A2.25 2.25 0 003 8.25v10.5A2.25 2.25 0 005.25 21h10.5A2.25 2.25 0 0018 18.75V10.5m-10.5 6L21 3m0 0h-5.25M21 3v5.25" />
                </svg>
              </a>
              <a :href="project.repoUrl" class="text-sm text-slate-400 hover:text-slate-600 dark:hover:text-white">
                Source Code
              </a>
            </div>
          </div>
        </article>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const projects = ref([
  {
    id: 1,
    title: 'E-Commerce Mobile App',
    description: 'Aplikasi belanja online berbasis mobile dengan fitur real-time tracking, payment gateway, dan UI super smooth.',
    image: 'https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=600&q=80', // nnti ganti pke asset lu bro
    platform: 'Android / iOS',
    tags: ['Vue 3', 'Capacitor', 'Tailwind'],
    demoUrl: '#',
    repoUrl: '#'
  },
  {
    id: 2,
    title: 'Task Management System',
    description: 'Aplikasi produktivitas untuk manajemen tugas tim, lengkap dengan chart analitik dan push notification.',
    image: 'https://images.unsplash.com/photo-1616469829581-73993eb86b02?auto=format&fit=crop&w=600&q=80',
    platform: 'PWA (Mobile First)',
    tags: ['Vuex', 'Tailwind', 'Firebase'],
    demoUrl: '#',
    repoUrl: '#'
  }
])
</script>