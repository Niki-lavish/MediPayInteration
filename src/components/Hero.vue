<script setup lang="ts">
import { ref, onMounted } from 'vue';

const medicalInstitutions = ref(0);
const partners = ref(0);
const salesRecords = ref(0);

// Helper function to generate a random number within a range
const randomInt = (min: number, max: number) => Math.floor(Math.random() * (max - min + 1)) + min;

const animateStat = (targetRef: { value: number }, endValue: number, totalDuration: number) => {
  // --- Animation Speed Adjustment ---
  const jumpPhaseDuration = 250; // Reduced from 400ms
  const countPhaseDuration = totalDuration - jumpPhaseDuration;
  
  // Phase 1: Rapid random jumping
  const jumpInterval = setInterval(() => {
    targetRef.value = randomInt(0, endValue);
  }, 40); // Reduced from 60ms for faster jumps

  // Phase 2: Stop jumping and start smooth counting from 0
  setTimeout(() => {
    clearInterval(jumpInterval);
    
    let startTime: number | null = null;
    const startValue = 0; // Start counting from 0 for a clean animation

    const step = (timestamp: number) => {
      if (!startTime) startTime = timestamp;
      const progress = Math.min((timestamp - startTime) / countPhaseDuration, 1);
      targetRef.value = Math.floor(progress * endValue);
      if (progress < 1) {
        window.requestAnimationFrame(step);
      } else {
        targetRef.value = endValue; // Ensure the final value is exactly the end value
      }
    };
    window.requestAnimationFrame(step);

  }, jumpPhaseDuration);
};

onMounted(() => {
  // --- Value and Duration Adjustment ---
  animateStat(medicalInstitutions, 30, 1100);  // Faster duration
  animateStat(partners, 70, 1200);            // Updated to 70 and faster duration
  animateStat(salesRecords, 150, 1300);         // Faster duration
});
</script>

<template>
  <section class="hero-section">
    <div class="hero-background"></div>
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <h1 class="hero-title">以人為本，提供最優質的服務</h1>
      <p class="hero-subtitle">多功能自助繳費服務</p>
      <p class="hero-subtitle-en">Harmonation Circulation Payment Kiosk</p>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-number">{{ medicalInstitutions }}+</div>
        <div class="stat-label">醫療機構</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">{{ partners }}+</div>
        <div class="stat-label">合作夥伴</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">{{ salesRecords }}+</div>
        <div class="stat-label">銷售實績</div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* --- Corrected Keyframes for Zooming IN --- */
@keyframes zoom-in-effect {
  from {
    transform: scale(1);
  }
  to {
    transform: scale(1.1);
  }
}

.hero-section {
  position: relative;
  height: 100vh;
  display: flex;
  flex-direction: column; 
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  overflow: hidden;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: url('../assets/hero-background.jpg') no-repeat center center/cover;
  animation: zoom-in-effect 4s ease-out forwards; /* Adjusted from 0.2s to 4s */
  z-index: 1;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 2;
}

.hero-content {
  position: relative;
  z-index: 3;
  max-width: 900px;
  padding: 0 2rem;
  margin-top: auto;
  margin-bottom: 4rem;
}

.hero-title {
  font-size: 3.2rem;
  font-weight: 600;
  margin-bottom: 1rem;
  text-shadow: 0 2px 8px rgba(0,0,0,0.5);
}

.hero-subtitle {
  font-size: 1.5rem;
  font-weight: 300;
  margin: 0.5rem 0;
}
.hero-subtitle-en {
  font-size: 1.2rem;
  font-weight: 300;
  letter-spacing: 1px;
  opacity: 0.9;
}

.hero-stats {
  position: relative;
  z-index: 3;
  display: flex;
  justify-content: space-around;
  width: 100%;
  max-width: 900px;
  padding: 2rem 1rem;
  margin-top: auto; 
  margin-bottom: 2rem;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-family: 'Roboto Mono', monospace; 
  font-size: 3.5rem;
  font-weight: 700;
  min-width: 120px; 
  text-align: center;
}

.stat-label {
  font-size: 1.1rem;
  font-weight: 300;
  margin-top: 0.5rem;
}

@media (max-width: 768px) {
  .hero-section {
    height: 90vh;
  }
  .hero-title {
    font-size: 2.5rem;
  }
  .hero-subtitle {
    font-size: 1.2rem;
  }
  .hero-stats {
    flex-direction: column;
    gap: 2rem;
    margin-bottom: 1rem;
    padding: 1rem;
  }
  .stat-number {
    font-size: 2.8rem;
    min-width: 100px;
  }
}
</style>
