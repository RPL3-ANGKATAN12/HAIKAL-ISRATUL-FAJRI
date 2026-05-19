<template>
  <nav class="sticky top-0 z-50 w-full border-b border-slate-200 bg-slate-50/80 backdrop-blur-md dark:border-slate-800 dark:bg-slate-950/80">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="flex h-16 items-center justify-between">
        
        <!-- Logo / Brand -->
        <div class="flex-shrink-0">
          <a href="#" class="text-xl font-bold tracking-tight text-indigo-600 dark:text-indigo-400">
            MyPorto
          </a>
        </div>

        <!-- Desktop Navigation (Layar Besar) -->
        <div class="hidden md:block">
          <div class="ml-10 flex items-center space-x-8">
            <a href="#" class="text-sm font-medium text-slate-700 transition-colors hover:text-indigo-600 dark:text-slate-300 dark:hover:text-indigo-400">Home</a>
            <a href="#" class="text-sm font-medium text-slate-500 transition-colors hover:text-indigo-600 dark:text-slate-300 dark:hover:text-indigo-400">Projects</a>
            <a href="#" class="text-sm font-medium text-slate-500 transition-colors hover:text-indigo-600 dark:text-slate-300 dark:hover:text-indigo-400">About</a>
            <a href="#" class="rounded-full bg-indigo-600 px-4 py-2 text-sm font-medium text-white transition-all hover:bg-indigo-700 active:scale-95 shadow-sm">
              Contact
            </a>
          </div>
        </div>

        <!-- Mobile Menu Button (Layar HP) -->
        <div class="flex md:hidden">
          <button 
            @click="isMenuOpen = !isMenuOpen" 
            type="button" 
            class="inline-flex items-center justify-center rounded-md p-2 text-slate-500 hover:bg-slate-200 hover:text-slate-700 focus:outline-none dark:text-slate-400 dark:hover:bg-slate-900 dark:hover:text-slate-200"
            aria-controls="mobile-menu" 
            :aria-expanded="isMenuOpen"
          >
            <span class="sr-only">Open main menu</span>
            
            <!-- Icon Hamburger -->
            <svg v-if="!isMenuOpen" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
            </svg>
            
            <!-- Icon Close -->
            <svg v-else class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

      </div>
    </div>

    <!-- Mobile Navigation Menu (Dropdown) -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="transform scale-95 opacity-0 -translate-y-2"
      enter-to-class="transform scale-100 opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="transform scale-100 opacity-100 translate-y-0"
      leave-to-class="transform scale-95 opacity-0 -translate-y-2"
    >
      <!-- Background dropdown mobile sekarang pakai bg-slate-50 & dark:bg-slate-950 biar serasi -->
      <div v-if="isMenuOpen" id="mobile-menu" class="border-b border-slate-200 bg-slate-50 px-2 pt-2 pb-4 shadow-lg dark:border-slate-800 dark:bg-slate-950 md:hidden">
        <div class="space-y-1 px-2">
          <a href="#" class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-200/50 hover:text-indigo-600 dark:text-slate-300 dark:hover:bg-slate-900 dark:hover:text-indigo-400">Home</a>
          <a href="#" class="block rounded-md px-3 py-2 text-base font-medium text-slate-500 hover:bg-slate-200/50 hover:text-indigo-600 dark:text-slate-300 dark:hover:bg-slate-900 dark:hover:text-indigo-400">Projects</a>
          <a href="#" class="block rounded-md px-3 py-2 text-base font-medium text-slate-500 hover:bg-slate-200/50 hover:text-indigo-600 dark:text-slate-300 dark:hover:bg-slate-900 dark:hover:text-indigo-400">About</a>
          <div class="mt-4 px-3">
            <a href="#" class="block w-full rounded-full bg-indigo-600 py-2.5 text-center text-base font-medium text-white shadow-sm hover:bg-indigo-700">
              Contact
            </a>
          </div>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
</script>