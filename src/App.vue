<template>
  <div id="app">
    <Header />
    <Hero />
    <FeatureBanner />
    <SystemSimulator />
    <PaymentBanner />
    <TechnicalSpecs />
    <ContactUs />
    <Footer />
  </div>
</template>

<script setup>
import Header from './components/Header.vue';
import Hero from './components/Hero.vue';
import FeatureBanner from './components/FeatureBanner.vue';
import SystemSimulator from './components/SystemSimulator.vue';
import PaymentBanner from './components/PaymentBanner.vue';
import TechnicalSpecs from './components/TechnicalSpecs.vue';
import ContactUs from './components/ContactUs.vue';
import Footer from './components/Footer.vue';

// The BannerSlogan component is no longer needed as its content is integrated or replaced.
</script>

<style scoped>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  background-color: #fff; /* Ensure a consistent white background */
}
</style>
