<template>
  <section class="feature-banner-section">
    <div class="scroll-down-arrow-container">
      <div class="scroll-down-arrow"></div>
    </div>
    <div class="gradient-bar">
      <h2 class="banner-text">快速繳費・智慧管理・精準找零</h2>
    </div>
  </section>
</template>

<script setup lang="ts">
// No script logic needed for this component yet.
</script>

<style scoped>
.feature-banner-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 4rem 0;
  background-color: #ffffff; 
}

.scroll-down-arrow-container {
  padding-bottom: 2rem; 
}

.scroll-down-arrow {
  width: 20px;
  height: 20px;
  border-left: 2px solid #333;
  border-bottom: 2px solid #333;
  transform: rotate(-45deg);
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0) rotate(-45deg);
  }
  40% {
    transform: translateY(10px) rotate(-45deg);
  }
  60% {
    transform: translateY(5px) rotate(-45deg);
  }
}

.gradient-bar {
  width: 100%;
  padding: 2.5rem 0;
  background: linear-gradient(90deg, #93F9B9, #89CFF0);
  display: flex;
  justify-content: center;
  align-items: center;
}

.banner-text {
  font-size: 2.2rem;
  font-weight: 600;
  color: white;
  text-shadow: 0 1px 4px rgba(0,0,0,0.1);
  letter-spacing: 2px;
}

@media (max-width: 768px) {
  .banner-text {
    font-size: 1.6rem;
  }

  .gradient-bar {
    padding: 2rem 0;
  }
}
</style>
