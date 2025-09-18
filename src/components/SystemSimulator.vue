<template>
  <section class="simulator-section">
    <div class="container">
      <h2>系統操作模擬</h2>
      <p>透過實際操作影片，快速了解我們的現金管理系統如何簡化您的日常作業。</p>
      <div class="video-container">
        <img src="../assets/simulator-bg.jpg" alt="System Simulator">
        <div class="play-button">
          <svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>

</script>

<style scoped>
.simulator-section {
  padding: 6rem 2rem;
  background-color: #F0F4F8;
  text-align: center;
}

.container h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: #005A9E;
  margin-bottom: 1rem;
}

.container p {
  font-size: 1.1rem;
  color: #555;
  max-width: 600px;
  margin: 0 auto 3rem auto;
}

.video-container {
  position: relative;
  max-width: 900px;
  margin: 0 auto;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
}

.video-container img {
  width: 100%;
  display: block;
}

.play-button {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  cursor: pointer;
  background-color: rgba(0, 90, 158, 0.7);
  border-radius: 50%;
  width: 120px;
  height: 120px;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: background-color 0.3s ease;
}

.play-button:hover {
  background-color: rgba(0, 90, 158, 0.9);
}

.play-button svg {
    margin-left: 6px;
}

</style>
