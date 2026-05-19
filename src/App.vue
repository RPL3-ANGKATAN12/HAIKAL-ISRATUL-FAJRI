<script setup>
import Headertest from './components/Headertest.vue';
import Footertest from './components/Footertest.vue';
</script>

<template>
 <div class="header">
  <Headertest />
 </div>

 <div class="isi">
  <RouterView />
 </div>

 <div class="footer">
  <Footertest />
 </div>
</template>
