<template>
  <section id="contact" class="contact-us-section">
    <div class="container">
      <div class="form-container">
        <div class="title-group">
          <h2>聯絡我們</h2>
          <p class="subtitle">CONTACT US</p>
          <p class="description">請填寫以下資訊，我們的專員將盡快與您聯繫。</p>
        </div>
        <form @submit.prevent="submitForm">
          <div class="form-group">
            <label for="name">姓名 <span class="required">*</span></label>
            <input type="text" id="name" v-model="form.name" placeholder="請輸入您的姓名" required>
          </div>
          <div class="form-group">
            <label for="company">公司名稱 <span class="required">*</span></label>
            <input type="text" id="company" v-model="form.company" placeholder="如適用，請輸入公司名稱">
          </div>
          <div class="form-group">
            <label for="phone">聯絡電話 <span class="required">*</span></label>
            <input type="tel" id="phone" v-model="form.phone" placeholder="請輸入您的聯絡電話" required>
          </div>
          <div class="form-group">
            <label for="email">電子郵件 <span class="required">*</span></label>
            <input type="email" id="email" v-model="form.email" placeholder="請輸入您的電子郵件地址" required>
          </div>
          <div class="form-group">
            <label for="message">留言 <span class="required">*</span></label>
            <textarea id="message" v-model="form.message" rows="5" placeholder="請簡述您的需求或問題"></textarea>
          </div>
          <div class="form-group-checkbox">
            <label>如何得知我們？</label>
            <div class="checkbox-options">
              <label><input type="checkbox" v-model="form.howDidYouHear" value="網路搜尋"> 網路搜尋</label>
              <label><input type="checkbox" v-model="form.howDidYouHear" value="社群媒體"> 社群媒體</label>
              <label><input type="checkbox" v-model="form.howDidYouHear" value="朋友推薦"> 朋友推薦</label>
              <label><input type="checkbox" v-model="form.howDidYouHear" value="展覽"> 展覽</label>
              <label><input type="checkbox" v-model="form.howDidYouHear" value="其他"> 其他</label>
            </div>
          </div>
          <div class="form-group-checkbox privacy-policy">
              <label>
                  <input type="checkbox" v-model="form.privacyPolicy" required>
                  我已閱讀並同意 <a href="#" target="_blank">隱私權政策</a> <span class="required">*</span>
              </label>
          </div>
          <button type="submit" class="submit-btn">送出</button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const form = ref({
  name: '',
  company: '',
  phone: '',
  email: '',
  message: '',
  howDidYouHear: [],
  privacyPolicy: false
});

const submitForm = () => {
  console.log('Form submitted:', form.value);
  alert('感謝您的填寫，我們將盡快與您聯繫！');
  // Reset form after submission
  form.value = {
    name: '',
    company: '',
    phone: '',
    email: '',
    message: '',
    howDidYouHear: [],
    privacyPolicy: false
  };
};
</script>

<style scoped>
.contact-us-section {
  position: relative;
  background-image: url('../assets/contact-us-bg.jpg');
  background-size: cover;
  background-position: center center;
  padding: 8rem 0; /* Horizontal padding is now handled by the container */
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

.container {
  width: 100%;
  max-width: 1140px; /* Standard max-width for content alignment */
  margin: 0 auto;
  padding: 0 2rem;
  position: relative;
  z-index: 2;
}

.form-container {
  max-width: 500px;
  margin-left: 0; /* Aligns to the left of the container */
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
  margin: 0;
}

.title-group .subtitle {
    font-size: 1rem;
    font-weight: 600;
    color: #a0b4c8;
    opacity: 0.7;
    margin-bottom: 0.5rem;
    letter-spacing: 1px;
}

.description {
  font-size: 1.1rem;
  color: #a0b4c8;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.25rem;
}

.form-group label,
.form-group-checkbox > label {
  display: block;
  margin-bottom: 0.75rem;
  font-weight: 500;
  font-size: 0.9rem;
  color: #cdd8e4;
  text-align: left;
}

.required {
  color: #ff4d4d;
}

input[type="text"],
input[type="tel"],
input[type="email"],
textarea {
  width: 100%;
  padding: 0.9rem 1rem;
  border: 1px solid #4a5d75;
  background-color: rgba(255, 255, 255, 0.9);
  font-size: 1rem;
  color: #333;
  border-radius: 4px;
  transition: all 0.3s ease;
  box-sizing: border-box;
}

input::placeholder, textarea::placeholder {
    color: #6c757d;
    text-align: left;
}

input:focus, textarea:focus {
    outline: none;
    border-color: #4dabf7;
    box-shadow: 0 0 0 3px rgba(77, 171, 247, 0.2);
}

.form-group-checkbox {
    margin-bottom: 1.5rem;
    text-align: left;
}

.checkbox-options {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1rem;
    justify-content: flex-start;
    padding-top: 0.5rem;
}

.checkbox-options label {
    display: flex;
    align-items: center;
    color: #cdd8e4;
    font-size: 0.9rem;
    cursor: pointer;
    margin-bottom: 0.5rem;
}

.checkbox-options input[type="checkbox"] {
    width: 1em;
    height: 1em;
    margin-right: 0.5rem;
}

.privacy-policy {
    text-align: left;
}

.privacy-policy label {
    display: flex;
    align-items: center;
}

.privacy-policy input[type="checkbox"] {
    margin-right: 0.5rem;
}

.privacy-policy a {
    color: #4dabf7;
    text-decoration: none;
}
.privacy-policy a:hover {
    text-decoration: underline;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease;
  margin-top: 1rem;
  box-sizing: border-box;
}

.submit-btn:hover {
  background-color: #0056b3;
}

@media (max-width: 768px) {
  .contact-us-section {
    padding: 4rem 1rem;
  }
  .container {
    padding: 0;
  }
  .form-container {
    max-width: 100%;
    margin: 0 auto;
  }
}

</style>