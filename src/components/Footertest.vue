<template>
  <footer class="w-full border-t border-slate-200 bg-slate-50 text-slate-600 dark:border-slate-800 dark:bg-slate-950 dark:text-slate-400">
    <div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
      
      <!-- Bagian Atas: Grid Konten -->
      <div class="grid grid-cols-1 gap-8 md:grid-cols-3 lg:grid-cols-4">
        
        <!-- Kolom 1: Brand & Bio Singkat -->
        <div class="md:col-span-1 lg:col-span-2">
          <a href="#" class="text-xl font-bold tracking-tight text-indigo-600 dark:text-indigo-400">
            MyPorto
          </a>
          <p class="mt-4 max-w-md text-sm leading-relaxed text-slate-500 dark:text-slate-400">
            A passionate Mobile and Web Developer specialized in building beautiful, responsive, and high-performance applications. Let's build something amazing together!
          </p>
        </div>

        <!-- Kolom 2: Navigasi Cepat -->
        <div>
          <h3 class="text-sm font-semibold tracking-wider text-slate-900 uppercase dark:text-slate-200">
            Navigation
          </h3>
          <ul role="list" class="mt-4 space-y-2.5">
            <li>
              <a href="#" class="text-sm hover:text-indigo-600 transition-colors dark:hover:text-indigo-400">Home</a>
            </li>
            <li>
              <a href="#" class="text-sm hover:text-indigo-600 transition-colors dark:hover:text-indigo-400">Projects</a>
            </li>
            <li>
              <a href="#" class="text-sm hover:text-indigo-600 transition-colors dark:hover:text-indigo-400">About Me</a>
            </li>
            <li>
              <a href="#" class="text-sm hover:text-indigo-600 transition-colors dark:hover:text-indigo-400">Contact</a>
            </li>
          </ul>
        </div>

        <!-- Kolom 3: Newsletter / Say Hello -->
        <div>
          <h3 class="text-sm font-semibold tracking-wider text-slate-900 uppercase dark:text-slate-200">
            Stay in Touch
          </h3>
          <p class="mt-4 text-sm text-slate-500 dark:text-slate-400">
            Get notified or just drop me a message.
          </p>
          <form @submit.prevent="handleSubscribe" class="mt-4 sm:flex sm:max-w-md">
            <label for="email-address" class="sr-only">Email address</label>
            <input 
              v-model="email"
              type="email" 
              name="email-address" 
              id="email-address" 
              required 
              class="w-full rounded-md border border-slate-300 bg-white px-4 py-2 text-sm text-slate-950 placeholder-slate-400 shadow-sm focus:border-indigo-500 focus:outline-none focus:ring-1 focus:ring-indigo-500 dark:border-slate-700 dark:bg-slate-900 dark:text-white dark:placeholder-slate-500" 
              placeholder="Enter your email" 
            />
            <div class="mt-3 rounded-md sm:mt-0 sm:ml-3 sm:flex-shrink-0">
              <button 
                type="submit" 
                class="flex w-full items-center justify-center rounded-md bg-indigo-600 px-4 py-2 text-sm font-medium text-white shadow-sm hover:bg-indigo-700 active:scale-95 transition-all focus:outline-none"
              >
                Send
              </button>
            </div>
          </form>
        </div>

      </div>

      <!-- Bagian Bawah: Sosmed & Copyright -->
      <div class="mt-12 border-t border-slate-200 pt-8 sm:flex sm:items-center sm:justify-between dark:border-slate-800">
        
        <!-- Sosmed Icons -->
        <div class="flex justify-center space-x-6 sm:order-2">
          
          <!-- LinkedIn -->
          <a href="#" class="text-slate-400 hover:text-indigo-600 transition-colors dark:hover:text-indigo-400">
            <span class="sr-only">LinkedIn</span>
            <svg class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/>
            </svg>
          </a>

          <!-- GitHub -->
          <a href="#" class="text-slate-400 hover:text-slate-900 transition-colors dark:hover:text-white">
            <span class="sr-only">GitHub</span>
            <svg class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24">
              <path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd" />
            </svg>
          </a>

          <!-- Instagram -->
          <a href="#" class="text-slate-400 hover:text-pink-600 transition-colors dark:hover:text-pink-400">
            <span class="sr-only">Instagram</span>
            <svg class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24">
              <path fill-rule="evenodd" d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.416 1.363.465 2.427.048 1.067.06 1.407.06 4.123v.08c0 2.643-.012 2.987-.06 4.043-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.416-2.427.465-1.067.048-1.407.06-4.123.06h-.08c-2.643 0-2.987-.012-4.043-.06-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.416-1.363-.465-2.427-.047-1.024-.06-1.379-.06-3.808v-.63c0-2.43.013-2.784.06-3.808.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363-.416 2.427-.465C8.901 2.013 9.256 2 11.685 2h.63zm-.081 1.802h-.468c-2.456 0-2.784.011-3.807.058-.975.045-1.504.207-1.857.344-.467.182-.8.398-1.15.748-.35.35-.566.683-.748 1.15-.137.353-.3.882-.344 1.857-.047 1.023-.058 1.351-.058 3.807v.468c0 2.456.011 2.784.058 3.807.045.975.207 1.504.344 1.857.182.466.399.8.748 1.15.35.35.683.566 1.15.748.353.137.882.3 1.857.344 1.054.048 1.37.058 4.041.058h.08c2.597 0 2.917-.01 3.96-.058.976-.045 1.505-.207 1.858-.344.466-.182.8-.398 1.15-.748.35-.35.566-.683.748-1.15.137-.353.3-.882.344-1.857.048-1.055.058-1.37.058-4.041v-.08c0-2.597-.01-2.917-.058-3.96-.045-.976-.207-1.505-.344-1.858a3.097 3.097 0 00-.748-1.15 3.098 3.098 0 00-1.15-.748c-.353-.137-.882-.3-1.857-.344-1.023-.047-1.351-.058-3.807-.058zM12 5.838a6.162 6.162 0 10.001 12.324 6.162 6.162 0 000-12.324zM12 16.4a4.4 4.4 0 110-8.8 4.4 4.4 0 010 8.8zm6.487-11.59a1.1 1.1 0 100 2.2 1.1 1.1 0 000-2.2z" clip-rule="evenodd" />
            </svg>
          </a>

        </div>

        <!-- Copyright -->
        <p class="mt-8 text-center text-sm text-slate-400 sm:order-1 sm:mt-0 dark:text-slate-500">
          &copy; 2026 MyPorto. All rights reserved. Built with Vue and Tailwind.
        </p>

      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')

const handleSubscribe = () => {
  // Fungsi penanganan form submit
  alert(`Thank you! ${email.value} has been added.`)
  email.value = ''
}
</script>