<template>
  <header :class="{ 'scrolled': isScrolled }">
    <nav class="container">
      <div class="logo">
        多功能智慧繳費服務
      </div>
      <ul class="nav-links">
        <li><a href="#contact">聯絡我們</a></li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const isScrolled = ref(false);

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 1.5rem 2rem;
  z-index: 1000;
  transition: background-color 0.3s ease, padding 0.3s ease, box-shadow 0.3s ease;
}

header.scrolled {
  background-color: #fff;
  color: #333;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  padding: 1rem 2rem;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
}

.logo {
  font-size: 1.2rem;
  font-weight: 600;
  color: #fff;
  transition: color 0.3s ease;
}

header.scrolled .logo {
  color: #005A9E;
}

.nav-links {
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  text-decoration: none;
  color: #fff;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border: 1px solid #fff;
  border-radius: 5px;
  transition: background-color 0.3s, color 0.3s, border-color 0.3s;
}

.nav-links a:hover {
  background-color: #fff;
  color: #005A9E;
}

header.scrolled .nav-links a {
    color: #005A9E;
    border-color: #005A9E;
}

header.scrolled .nav-links a:hover {
    background-color: #005A9E;
    color: #fff;
}

/* Responsive */
@media (max-width: 768px) {
  header {
    padding: 1rem 1.5rem;
  }
  .logo {
    font-size: 1rem;
  }
  .nav-links a {
    font-size: 0.9rem;
    padding: 0.4rem 0.8rem;
  }
}
</style>
