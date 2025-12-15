<script setup>
import Navbar from './components/Navbar.vue'
import AppFooter from './components/AppFooter.vue'
</script>

<template>
  <div class="site-shell">
    <Navbar />
    <main class="content-area">
      <router-view />
    </main>
    <AppFooter />
  </div>
</template>

<style scoped>
.site-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: url('data:image/svg+xml,%3Csvg width="160" height="160" viewBox="0 0 160 160" xmlns="http://www.w3.org/2000/svg"%3E%3Cdefs%3E%3ClinearGradient id="g" x1="0" y1="0" x2="1" y2="1"%3E%3Cstop stop-color="%23ffe1ef" stop-opacity="0.8"/%3E%3Cstop offset="1" stop-color="%23fff"/%3E%3C/linearGradient%3E%3C/defs%3E%3Ccircle cx="20" cy="20" r="20" fill="url(%23g)" /%3E%3C/svg%3E')
    repeat;
}

.content-area {
  flex: 1;
  padding: 2rem 1.5rem 0;
}

@media (min-width: 992px) {
  .content-area {
    padding: 3rem 3rem 0;
  }
}
</style>
