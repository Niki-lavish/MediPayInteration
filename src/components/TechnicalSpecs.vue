<template>
  <section id="specs" class="specs-section">
    <div class="container">
      <h2>內外工業電腦</h2>
      <p class="subtitle">高效能、高穩定性的硬體核心</p>
      <div class="specs-container">
        <!-- Spec Card 1 -->
        <div class="spec-card">
          <div class="spec-image">
             <img src="../assets/tech-specs-pc.png" alt="Embedded Industrial Computer">
          </div>
          <div class="spec-content">
            <h3>內建工業電腦</h3>
            <div class="spec-grid">
                <div class="spec-item"><span>CPU</span>Intel i3 / i5 / i7</div>
                <div class="spec-item"><span>RAM</span>DDR3 8G / 16G</div>
                <div class="spec-item"><span>儲存</span>SSD 128G / 256G</div>
                <div class="spec-item"><span>螢幕</span>21.5" 工業級液晶螢幕</div>
                <div class="spec-item"><span>觸控</span>紅外線 / 電容式</div>
            </div>
          </div>
        </div>
        <!-- Spec Card 2 -->
        <div class="spec-card">
           <div class="spec-image">
             <img src="../assets/tech-specs-cash-module.png" alt="Recycling Cash Module">
          </div>
          <div class="spec-content">
            <h3>循環式現金模組</h3>
            <div class="spec-grid">
                <div class="spec-item"><span>鈔票</span>四個循環模組</div>
                <div class="spec-item"><span>幣別</span>台幣</div>
                <div class="spec-item"><span>容量</span>300-500張/模組</div>
                <div class="spec-item"><span>硬幣</span>8種面額循環</div>
                <div class="spec-item"><span>點收</span>10-12枚/秒</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.specs-section {
  padding: 8rem 2rem;
  background-color: #F8F9FA; /* Light gray background */
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  text-align: center;
}

h2 {
  font-size: 2.8rem;
  font-weight: 800;
  color: #2c3e50;
  margin-bottom: 0.5rem;
}

.subtitle {
    font-size: 1.2rem;
    color: #666;
    margin-bottom: 5rem;
}

.specs-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 4rem;
  text-align: left;
}

.spec-card {
  background: #ffffff;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.spec-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.12);
}

.spec-image {
    background-color: #E9ECEF;
    padding: 2rem;
    text-align: center;
}

.spec-image img {
  width: 100%;
  max-width: 300px;
  height: auto;
  object-fit: contain;
}

.spec-content {
    padding: 2.5rem;
}

.spec-content h3 {
  font-size: 1.8rem;
  font-weight: 700;
  color: #005A9E;
  margin-bottom: 2rem;
  border-bottom: 2px solid #005A9E;
  padding-bottom: 1rem;
}

.spec-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
}

.spec-item {
    font-size: 1rem;
    color: #333;
}

.spec-item span {
  font-weight: 600;
  color: #005A9E;
  display: block;
  margin-bottom: 0.25rem;
  font-size: 0.9rem;
  text-transform: uppercase;
}

@media (max-width: 992px) {
    .specs-container {
        grid-template-columns: 1fr;
        gap: 3rem;
    }
}

</style>
