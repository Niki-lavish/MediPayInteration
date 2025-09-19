<template>
  <div class="payment-banner">
    <div class="banner-content">
      <h1>多元支付方式</h1>
      <h2>享受更貼「新」的服務</h2>
    </div>
  </div>
</template>

<script setup>

</script>

<style scoped>
.payment-banner {
  position: relative;
  height: 70vh; /* Increased from 60vh to 70vh */
  background-image: url('../assets/payment-banner-bg.jpg');
  background-size: cover;
  background-position: center;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: white;
}

.payment-banner::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
}

.banner-content {
  position: relative;
  z-index: 1;
  padding: 2rem;
  border-top: 2px solid white;
  border-bottom: 2px solid white;
  display: inline-block;
}

.banner-content h1 {
  font-size: 3rem;
  font-weight: 700;
  margin: 0;
}

.banner-content h2 {
  font-size: 2rem;
  font-weight: 400;
  margin: 0.5rem 0 0 0;
}

@media (max-width: 768px) {
  .banner-content h1 {
    font-size: 2.2rem;
  }
  .banner-content h2 {
    font-size: 1.5rem;
  }
}
</style>
