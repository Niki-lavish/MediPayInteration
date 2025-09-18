<template>
  <section class="slogan-banner">
    <div class="container">
      <h2>快速繳費・智慧管理・輕鬆找零</h2>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.slogan-banner {
  padding: 4rem 2rem;
  background: linear-gradient(90deg, #84fab0 0%, #8fd3f4 100%);
  text-align: center;
}

h2 {
  color: #fff;
  font-size: 2.2rem;
  font-weight: 600;
  text-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .slogan-banner {
    padding: 3rem 1.5rem;
  }
  h2 {
    font-size: 1.8rem;
  }
}
</style>
