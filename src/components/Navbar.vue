<template>
  <header class="nav-shell">
    <nav class="navbar">
      <div class="navbar-brand">
        <router-link to="/" class="brand-link">
          <span class="brand-emblem">LT</span>
          Lady T Salon
        </router-link>
      </div>

      <button class="menu-toggle" @click="toggleMenu" :aria-expanded="isOpen">
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul class="navbar-menu" :class="{ open: isOpen }">
        <li v-for="item in navItems" :key="item.path">
          <router-link :to="item.path" class="nav-link" @click="closeMenu">
            {{ item.label }}
          </router-link>
        </li>
        <li class="cta">
          <router-link to="/contact" class="book-btn" @click="closeMenu">
            Book an Appointment
          </router-link>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const navItems = [
  { path: '/', label: 'Home' },
  { path: '/about', label: 'About' },
  { path: '/services', label: 'Services' },
  { path: '/gallery', label: 'Gallery' },
  { path: '/contact', label: 'Contact' }
]

const isOpen = ref(false)
const toggleMenu = () => {
  isOpen.value = !isOpen.value
}
const closeMenu = () => {
  isOpen.value = false
}
</script>

<style scoped>
.nav-shell {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(14px);
  box-shadow: 0 12px 32px rgba(231, 84, 128, 0.08);
}

.navbar {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 2rem;
}

.navbar-brand .brand-link {
  font-size: 1.35rem;
  font-weight: 700;
  color: #cc2d74;
  text-decoration: none;
  letter-spacing: 1px;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
}

.brand-emblem {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: linear-gradient(135deg, #ffadc6, #ff64a6);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  font-weight: 800;
  box-shadow: 0 10px 18px rgba(255, 112, 179, 0.35);
}

.navbar-menu {
  display: flex;
  gap: 1.5rem;
  list-style: none;
  margin: 0;
  padding: 0;
  align-items: center;
}

.nav-link {
  font-size: 1rem;
  color: #d34180;
  text-decoration: none;
  font-weight: 600;
  position: relative;
  padding: 0.25rem 0;
  transition: color 0.2s ease;
}

.nav-link::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -4px;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, #ff7bb7, #ffa7cf);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.2s ease;
}

.nav-link[aria-current='page'],
.nav-link:hover {
  color: #b91562;
}

.nav-link[aria-current='page']::after,
.nav-link:hover::after {
  transform: scaleX(1);
}

.book-btn {
  background: linear-gradient(120deg, #ff7bb7, #ff4f9a);
  color: #fff;
  padding: 0.6rem 1.5rem;
  border-radius: 999px;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 12px 24px rgba(255, 111, 168, 0.35);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
}

.book-btn::after {
  content: '→';
  font-size: 1rem;
}

.book-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 16px 32px rgba(255, 111, 168, 0.45);
}

.menu-toggle {
  display: none;
  background: transparent;
  border: none;
  flex-direction: column;
  gap: 4px;
  padding: 0.5rem;
  cursor: pointer;
}

.menu-toggle span {
  width: 22px;
  height: 2px;
  background: #cc2d74;
  border-radius: 2px;
}

@media (max-width: 900px) {
  .menu-toggle {
    display: flex;
  }

  .navbar {
    flex-wrap: wrap;
  }

  .navbar-menu {
    flex-direction: column;
    width: 100%;
    margin-top: 1rem;
    display: none;
    background: rgba(255, 255, 255, 0.95);
    border-radius: 20px;
    padding: 1.5rem;
    box-shadow: 0 15px 30px rgba(226, 85, 131, 0.12);
  }

  .navbar-menu.open {
    display: flex;
  }

  .cta {
    width: 100%;
  }

  .book-btn {
    width: 100%;
    justify-content: center;
  }
}
</style>
