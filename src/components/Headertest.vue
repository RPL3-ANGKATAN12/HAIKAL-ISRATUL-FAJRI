<script setup>
import { ref } from 'vue'

// State untuk buka/tutup menu mobile
const isMenuOpen = ref(false)

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}
</script>

<template>
  <header class="relative z-50 bg-white shadow-sm border-b border-gray-100">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <!-- Tinggi header otomatis: h-14 di HP, h-16 di desktop -->
      <div class="flex h-14 md:h-16 items-center justify-between">
        
        <!-- 1. AREA LOGO (Bisa diganti lewat slot #logo) -->
        <div class="flex-shrink-0">
          <slot name="logo">
            <a href="#" class="flex items-center gap-2 md:gap-3 group">
              <div class="w-8 h-8 md:w-10 md:h-10 bg-emerald-500 rounded-xl flex items-center justify-center text-white font-bold text-sm md:text-base shadow-sm group-hover:bg-emerald-600 transition-colors">
                W
              </div>
              <span class="text-lg md:text-xl font-bold text-slate-800 tracking-tight">WebKeren</span>
            </a>
          </slot>
        </div>

        <!-- 2. NAVIGASI DESKTOP (Disembunyikan di HP) -->
        <nav class="hidden md:block">
          <slot name="navigation">
            <ul class="flex gap-8 text-gray-600 font-medium text-sm md:text-base">
              <li><a href="/" class="hover:text-emerald-500 transition-colors">Tentang Kami</a></li>
              <li><a href="#services" class="hover:text-emerald-500 transition-colors">Layanan</a></li>
              <li><a href="#contact" class="hover:text-emerald-500 transition-colors">Kontak</a></li>
            </ul>
          </slot>
        </nav>

        <!-- 3. TOMBOL AKSI DESKTOP (Disembunyikan di HP) -->
        <div class="hidden md:flex items-center gap-3">
          <slot name="actions">
            <button class="font-semibold text-gray-600 hover:text-emerald-600 text-sm md:text-base transition-colors px-3 py-2 rounded-lg hover:bg-gray-50">
              Masuk
            </button>
            <button class="px-4 py-2 text-sm md:text-base text-white bg-emerald-500 rounded-xl hover:bg-emerald-600 transition-colors font-medium shadow-sm shadow-emerald-100">
              Daftar
            </button>
          </slot>
        </div>

        <!-- 4. TOMBOL HAMBURGER (Otomatis muncul di HP) -->
        <div class="flex md:hidden">
          <button 
            @click="toggleMenu" 
            type="button" 
            class="inline-flex items-center justify-center rounded-lg p-2 text-gray-500 hover:bg-gray-50 hover:text-gray-700 focus:outline-none"
          >
            <!-- Ikon berubah dinamis (Hamburger / Close) -->
            <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
              <path v-if="!isMenuOpen" stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
              <path v-else stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

      </div>
    </div>

    <!-- 5. MENU OVERLAY MOBILE (Otomatis menyesuaikan ukuran layar HP) -->
    <div v-show="isMenuOpen" class="md:hidden border-t border-gray-100 bg-white px-4 py-4 shadow-lg text-sm font-medium">
      <nav class="flex flex-col gap-1 mb-4">
        <!-- Menggunakan isi yang sama dengan menu desktop -->
        <slot name="navigation">
          <a href="/" class="block py-2.5 px-3 rounded-lg text-gray-600 hover:bg-gray-50 hover:text-emerald-500">Tentang Kami</a>
          <a href="#services" class="block py-2.5 px-3 rounded-lg text-gray-600 hover:bg-gray-50 hover:text-emerald-500">Layanan</a>
          <a href="#contact" class="block py-2.5 px-3 rounded-lg text-gray-600 hover:bg-gray-50 hover:text-emerald-500">Kontak</a>
        </slot>
      </nav>
      
      <div class="flex flex-col gap-2 pt-4 border-t border-gray-100">
        <slot name="actions">
          <button class="w-full font-semibold text-gray-600 hover:text-emerald-600 text-center py-2.5 rounded-lg hover:bg-gray-50">
            Masuk
          </button>
          <button class="w-full px-4 py-2.5 text-center text-white bg-emerald-500 rounded-xl hover:bg-emerald-600 font-medium shadow-sm">
            Daftar
          </button>
        </slot>
      </div>
    </div>
  </header>
</template>