<template>
  <section id="contact" class="contact-us-section">
    <div class="form-container">
      <div class="title-group">
        <h2>聯絡我們</h2>
        <p class="description">請填寫以下資訊，我們的專員將盡快與您聯繫。</p>
      </div>
      <form @submit.prevent="submitForm">
        <div class="form-group">
          <label for="service">服務項目</label>
          <select id="service" v-model="form.service">
            <option disabled value="">請選擇</option>
            <option>現金解決方案</option>
            <option>系統整合諮詢</option>
            <option>硬體租賃</option>
            <option>其他</option>
          </select>
        </div>
        <div class="form-group">
          <label for="company">公司名稱</label>
          <input type="text" id="company" v-model="form.company" placeholder="請輸入公司名稱">
        </div>
        <div class="form-group">
          <label for="contactPerson">聯絡人</label>
          <input type="text" id="contactPerson" v-model="form.contactPerson" placeholder="請輸入您的姓名" required>
        </div>
        <div class="form-group">
          <label for="phone">聯絡電話</label>
          <input type="tel" id="phone" v-model="form.phone" placeholder="請輸入您的聯絡電話" required>
        </div>
        <div class="form-group">
          <label for="email">電子郵件</label>
          <input type="email" id="email" v-model="form.email" placeholder="請輸入您的電子郵件地址" required>
        </div>
        <div class="form-group">
          <label for="feedback">意見與回饋</label>
          <textarea id="feedback" v-model="form.feedback" rows="4" placeholder="請簡述您的需求或問題"></textarea>
        </div>
        <button type="submit" class="submit-btn">送出</button>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const form = ref({
  service: '',
  company: '',
  contactPerson: '',
  phone: '',
  email: '',
  feedback: '',
});

const submitForm = () => {
  console.log('Form submitted:', form.value);
  alert('感謝您的填寫，我們將盡快與您聯繫！');
  // Reset form after submission
  form.value = {
    service: '',
    company: '',
    contactPerson: '',
    phone: '',
    email: '',
    feedback: '',
  };
};
</script>

<style scoped>
.contact-us-section {
  position: relative;
  background-image: url('../assets/contact-us-bg.jpg');
  background-size: cover;
  background-position: center center;
  padding: 8rem 2rem;
}

.contact-us-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to right, rgba(10, 25, 47, 0.95) 40%, rgba(10, 25, 47, 0.6) 100%);
}

.form-container {
  position: relative;
  z-index: 2;
  max-width: 600px;
  margin-left: 0;
  margin-right: auto;
  padding: 3rem;
  background: rgba(1, 1, 1, 0.3);
  border-radius: 8px;
  backdrop-filter: blur(10px);
}

.title-group {
  margin-bottom: 2.5rem;
  text-align: left;
}

.title-group h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 0.75rem;
}

.description {
  font-size: 1.1rem;
  color: #a0b4c8;
}

.form-group {
  margin-bottom: 1.75rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.75rem;
  font-weight: 500;
  font-size: 0.9rem;
  color: #cdd8e4;
}

input[type="text"],
input[type="tel"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 0.9rem 0.5rem;
  border: none;
  border-bottom: 2px solid #4a5d75;
  background-color: transparent;
  font-size: 1rem;
  color: #ffffff;
  transition: border-color 0.3s ease;
}

select {
    background-color: #0A192F;
    padding: 0.9rem;
}

input:-webkit-autofill, 
input:-webkit-autofill:hover, 
input:-webkit-autofill:focus, 
input:-webkit-autofill:active {
    -webkit-box-shadow: 0 0 0 30px #0A192F inset !important;
    -webkit-text-fill-color: #fff !important;
}

input::placeholder, textarea::placeholder {
    color: #6c757d;
}

input:focus, select:focus, textarea:focus {
    outline: none;
    border-color: #4dabf7;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background-color: #00A99D;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease;
  margin-top: 1rem;
}

.submit-btn:hover {
  background-color: #00877A;
}


@media (max-width: 768px) {
  .contact-us-section {
    background-position: center;
    padding: 4rem 1rem;
  }
  .contact-us-section::before {
    background: rgba(10, 25, 47, 0.95);
  }
  .form-container {
    max-width: 100%;
    margin: 0 auto;
    padding: 2rem;
  }
}
</style>
