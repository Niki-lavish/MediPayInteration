<template>
  <section class="payment-banner-section">
    <div class="overlay"></div>
    <div class="banner-content">
      <h2>多元支付，一機搞定</h2>
      <div class="divider"></div>
      <p>現金｜電子支付｜掃碼支付</p>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.payment-banner-section {
  position: relative;
  background: url('../assets/payment-banner-bg.jpg') no-repeat center center/cover;
  padding: 8rem 2rem; /* Increased padding */
  text-align: center;
  color: white;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 45, 80, 0.8); /* Darker, more sophisticated overlay */
}

.banner-content {
  position: relative;
  z-index: 2;
  max-width: 900px; /* Increased max-width */
  margin: 0 auto;
}

h2 {
  font-size: 3.2rem; /* Slightly larger font size */
  font-weight: 800; /* Bolder font */
  margin-bottom: 0.5rem;
  text-shadow: 0 2px 8px rgba(0,0,0,0.3);
}

.divider {
  width: 150px; /* Wider divider */
  height: 3px;
  background: #ffffff; /* White divider */
  margin: 1.5rem auto;
  border-radius: 2px;
}

p {
  font-size: 1.4rem; /* Larger font size for subtitle */
  font-weight: 400; /* Regular weight */
  line-height: 1.7;
  letter-spacing: 1px; /* Add some letter spacing */
}

@media (max-width: 768px) {
  .payment-banner-section {
    padding: 6rem 2rem;
  }
  h2 {
    font-size: 2.6rem;
  }
  p {
    font-size: 1.2rem;
  }
}
</style>
