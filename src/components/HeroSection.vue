<!-- components/HeroSection.vue -->
<template>
  <section class="relative overflow-hidden bg-white py-20 dark:bg-slate-900 sm:py-28">
    <!-- Ornamen Background -->
    <div class="absolute top-0 left-1/2 -z-10 h-[600px] w-[600px] -translate-x-1/2 rounded-full bg-indigo-50/50 blur-3xl dark:bg-indigo-950/20"></div>

    <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
      <!-- Badge Status -->
      <div class="inline-flex items-center rounded-full bg-indigo-50 px-3 py-1 text-xs font-medium text-indigo-700 dark:bg-indigo-950/50 dark:text-indigo-300">
        <span class="mr-1.5 flex h-2 w-2 rounded-full bg-emerald-500 animate-pulse"></span>
        Available for Freelance / Full-time Job
      </div>

      <!-- Main Headline -->
      <h1 class="mt-6 text-4xl font-extrabold tracking-tight text-slate-900 dark:text-white sm:text-5xl md:text-6xl">
        Hi, I'm <span class="text-indigo-600 dark:text-indigo-400">Your Name</span> <br />
        <span class="text-xl sm:text-3xl md:text-4xl font-bold text-slate-500 dark:text-slate-400">
          Crafting Seamless Mobile Experiences
        </span>
      </h1>

      <!-- Sub-headline -->
      <p class="mx-auto mt-6 max-w-2xl text-base leading-relaxed text-slate-600 dark:text-slate-400 sm:text-lg">
        Saya seorang Mobile App Developer yang fokus membangun aplikasi responsif, berkinerja tinggi, dan memiliki interaksi yang intuitif menggunakan teknologi modern.
      </p>

      <!-- CTA Buttons -->
      <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
        <a href="#projects" class="w-full sm:w-auto rounded-full bg-indigo-600 px-8 py-3.5 text-sm font-semibold text-white shadow-md hover:bg-indigo-700 transition-all active:scale-95 text-center">
          View My Work
        </a>
        <a href="#contact" class="w-full sm:w-auto rounded-full border border-slate-300 bg-white px-8 py-3.5 text-sm font-semibold text-slate-700 shadow-sm hover:bg-slate-50 transition-all active:scale-95 text-center dark:border-slate-700 dark:bg-slate-800 dark:text-slate-200 dark:hover:bg-slate-700">
          Let's Talk
        </a>
      </div>
    </div>
  </section>
</template>