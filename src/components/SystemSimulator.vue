<template>
  <section class="feature-section-one">
    <div class="container feature-container">
      <div class="feature-text">
        <h3>單次大量投入，效率再升級</h3>
        <p>為解決高人流環境下的繳費瓶頸，設備採用高容量現金模組，支援紙鈔一次投入達30張，硬幣達50枚。搭配ATM等級的辨識技術與智慧找零，可有效減少顧客等待時間、提升繳費效率，也讓後台現金管理更有彈性。</p>
      </div>
      <div class="feature-image">
        <img src="../assets/feature-bulk-cash.jpg" alt="大量投入現金">
      </div>
    </div>
  </section>

  <section class="feature-section-two">
    <div class="container feature-container">
      <div class="feature-image">
        <img src="../assets/feature-banknote-recognition.jpg" alt="全向紙鈔辨識">
      </div>
      <div class="feature-text">
        <h3>全向紙鈔辨識，自動導正不卡關</h3>
        <p>紙鈔辨識模組支援100、200、500、1,000、2,000元五種面額，不僅反應快速、辨識準確，更具備全向進鈔設計，與軌道自動導正，不需調整紙鈔方向也能順利存入。有效降低卡鈔與誤吞率，提升繳費過程穩定度。</p>
      </div>
    </div>
  </section>

  <section class="feature-section-three">
    <div class="container feature-container">
      <div class="feature-text">
        <h3>條碼掃描支付，一站式完成繳費與列印</h3>
        <p>支援一維/二維條碼掃描功能，可直接掃描藥單或批價單上的條碼，即可自動讀取繳費資訊。系統將引導完成付款流程，並於付款後立即列印收據，省去人工核對與等候時間，提升院內作業效率。</p>
      </div>
      <div class="feature-image">
        <img src="../assets/feature-barcode-payment.jpg" alt="條碼掃描支付">
      </div>
    </div>
  </section>

  <section class="feature-section-four">
    <div class="container feature-container">
      <div class="feature-image">
        <img src="../assets/feature-virtual-nh-card.jpg" alt="虛擬健保卡">
      </div>
      <div class="feature-text">
        <h3>支援掃描虛擬健保卡，繳費流程再進化</h3>
        <p>支援健保署推行之虛擬健保卡功能，民眾可直接出示手機內的 QR Code，由機台掃碼完成身分驗證與繳費程序。全程無需插卡或接觸實體卡片，提升院內自助操作效率，同時減少接觸風險，符合防疫需求。</p>
      </div>
    </div>
  </section>

  <section class="simulator-section">
    <div class="container">
      <h2>系統操作模擬</h2>
      <p>透過實際操作影片，快速了解我們的現金管理系統如何簡化您的日常作業。</p>
      <img src="../assets/atm-monitor.png" alt="監視器" style="width: 35px; height: 35px; margin: 1rem auto 2rem auto; display: block;">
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
  margin: 0 auto 1.5rem auto;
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

/* Feature Section Styles */
.feature-section-one,
.feature-section-two,
.feature-section-three,
.feature-section-four {
  padding: 6rem 2rem;
  background-color: #ffffff;
}

.feature-container {
  display: flex;
  align-items: center;
  gap: 4rem;
  max-width: 1200px;
  margin: 0 auto;
}

.feature-text {
  flex: 1;
  text-align: left;
}

.feature-text h3 {
  font-size: 2.2rem;
  font-weight: 700;
  color: #005A9E;
  margin-bottom: 1.5rem;
}

.feature-text p {
  font-size: 1.1rem;
  color: #333;
  line-height: 1.8;
}

.feature-image {
  flex: 1;
}

.feature-image img {
  width: 100%;
  border-radius: 10px;
  box-shadow: 0 15px 30px rgba(0,0,0,0.1);
}

@media (max-width: 768px) {
  .feature-container {
    flex-direction: column !important; /* Important to override for all feature sections */
  }

  .feature-section-two .feature-container,
  .feature-section-four .feature-container {
    flex-direction: column-reverse !important;
  }
}
</style>
