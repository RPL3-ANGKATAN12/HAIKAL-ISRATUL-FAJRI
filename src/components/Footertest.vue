<template>
  <footer class="bg-white border-t border-gray-100 text-gray-600 text-sm">
    <div class="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8 md:py-12">
      
      <!-- GRID UTAMA: Otomatis 1 kolom di HP, 4 kolom di Desktop -->
      <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 md:grid-cols-4">
        
        <!-- Kolom 1: Brand/Logo (Ukuran teks otomatis menyesuaikan) -->
        <div class="flex flex-col gap-3">
          <slot name="brand">
            <div class="flex items-center gap-2">
              <div class="w-7 h-7 bg-emerald-500 rounded-lg flex items-center justify-center text-white font-bold text-xs">
                W
              </div>
              <span class="text-base md:text-lg font-bold text-slate-800 tracking-tight">WebKeren</span>
            </div>
            <p class="text-xs md:text-sm text-gray-500 leading-relaxed max-w-xs">
              Membangun solusi digital terbaik untuk membantu bisnis Anda tumbuh lebih cepat dan efisien.
            </p>
          </slot>
        </div>

        <!-- Kolom 2: Tautan Produk -->
        <div>
          <h3 class="font-semibold text-slate-800 mb-3 md:mb-4 text-xs md:text-sm tracking-wider uppercase">Produk</h3>
          <slot name="links-products">
            <ul class="space-y-2.5 text-xs md:text-sm font-medium">
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Fitur Utama</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Integrasi</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Harga</a></li>
            </ul>
          </slot>
        </div>

        <!-- Kolom 3: Tautan Perusahaan -->
        <div>
          <h3 class="font-semibold text-slate-800 mb-3 md:mb-4 text-xs md:text-sm tracking-wider uppercase">Perusahaan</h3>
          <slot name="links-company">
            <ul class="space-y-2.5 text-xs md:text-sm font-medium">
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Tentang Kami</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Karir</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Blog</a></li>
            </ul>
          </slot>
        </div>

        <!-- Kolom 4: Tautan Legal / Bantuan -->
        <div>
          <h3 class="font-semibold text-slate-800 mb-3 md:mb-4 text-xs md:text-sm tracking-wider uppercase">Bantuan</h3>
          <slot name="links-legal">
            <ul class="space-y-2.5 text-xs md:text-sm font-medium">
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Hubungi Kami</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Kebijakan Privasi</a></li>
              <li><a href="#" class="hover:text-emerald-500 transition-colors">Syarat & Ketentuan</a></li>
            </ul>
          </slot>
        </div>

      </div>

      <!-- AREA BAWAH: Hak Cipta dan Sosial Media -->
      <!-- Di HP susunannya ke bawah (flex-col), di desktop sejajar menyamping (md:flex-row) -->
      <div class="mt-10 pt-6 border-t border-gray-100 flex flex-col-reverse md:flex-row items-center justify-between gap-4 text-xs text-gray-500">
        
        <div>
          <slot name="copyright">
            <p>&copy; 2026 WebKeren. Hak Cipta Dilindungi.</p>
          </slot>
        </div>

        <!-- Ikon Sosial Media Bawaan -->
        <div class="flex items-center gap-4">
          <slot name="socials">
            <a href="#" class="hover:text-emerald-500 transition-colors" aria-label="Twitter">
              <svg class="h-4 w-4 md:h-5 md:w-5" fill="currentColor" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
            </a>
            <a href="#" class="hover:text-emerald-500 transition-colors" aria-label="Instagram">
              <svg class="h-4 w-4 md:h-5 md:w-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" viewBox="0 0 24 24"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37zM17.5 6.5h.01"/></svg>
            </a>
          </slot>
        </div>

      </div>
    </div>
  </footer>
</template>