<template>
  <div class="spec-background">
    <div class="spec-container">
      <!-- Embedded Industrial PC Section -->
      <div class="spec-section">
        <div class="spec-image">
          <img src="../assets/tech-specs-pc.png" alt="Industrial PC">
        </div>
        <div class="spec-table-container">
          <h2>內建工業電腦</h2>
          <p class="subtitle">EMBEDDED INDUSTRIAL PC</p>
          <table class="spec-table pc-specs-table">
            <tbody>
              <tr>
                <th>電腦配置</th>
                <td>
                  <strong>處理器:</strong> Intel Core i5 第十代處理器<br>
                  <strong>記憶體:</strong> DDR4 8GB<br>
                  <strong>硬碟容量:</strong> 256GB SSD
                </td>
              </tr>
              <tr>
                <th>作業系統</th>
                <td>Windows 11 企業版 or 專業版</td>
              </tr>
              <tr>
                <th>喇叭</th>
                <td>內建高傳真喇叭, 可調整音量</td>
              </tr>
              <tr>
                <th>印表機</th>
                <td>熱感式印表機(紙張寬度8cm)具自動裁切功能, 收據印表機(進紙匣250張)</td>
              </tr>
              <tr>
                <th>掃描器</th>
                <td>條碼掃描器, 支援掃描一維/二維條碼</td>
              </tr>
              <tr>
                <th>讀卡機</th>
                <td>內建智慧卡讀卡機, 支援讀取IC晶片卡</td>
              </tr>
              <tr>
                <th>機體</th>
                <td>機體採人體工學設計, 並提供支撐可穩立於地面</td>
              </tr>
               <tr>
                <th>機體尺寸</th>
                <td>65 X 75 X 167 cm (W x D x H)</td>
              </tr>
              <tr>
                <th>EDC讀卡機</th>
                <td>內含擴充槽位, 可安裝銀行提供之EDC讀卡機, 提供金融卡(晶片/感應)或信用卡(晶片/感應)繳費</td>
              </tr>
              <tr>
                <th>攝影鏡頭/錄影機</th>
                <td>超廣角攝影鏡頭x4 + 數位錄影機</td>
              </tr>
              <tr>
                <th>I/O擴充槽</th>
                <td>乙太網路 RJ45 連接埠x2, RS-232 介面 x6, USB 介面 x8</td>
              </tr>
              <tr>
                <th>散熱設計</th>
                <td>散熱風扇 x3</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Revolving Cash Module Section -->
      <div class="spec-section reverse">
        <div class="spec-image">
          <img src="../assets/tech-specs-cash-module.png" alt="Cash Module">
        </div>
        <div class="spec-table-container">
          <h2>循環式現金模組</h2>
          <p class="subtitle">REVOLVING CASH MODULE</p>
          <table class="spec-table three-col-table">
            <thead>
              <tr>
                <th></th>
                <th>紙鈔模組</th>
                <th>硬幣模組</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <th>最大容量</th>
                <td data-label="紙鈔模組">850張<br>收集鈔箱(450張)x1<br>循環鈔箱(100張)x4</td>
                <td data-label="硬幣模組">約2500枚(10元)<br>溢流帶盒(1800枚)x1<br>循環幣盒(110枚)x8</td>
              </tr>
              <tr>
                <th>入口容量</th>
                <td data-label="紙鈔模組">30張/1次</td>
                <td data-label="硬幣模組">50枚/1次</td>
              </tr>
              <tr>
                <th>出口容量</th>
                <td data-label="紙鈔模組">30張/1次</td>
                <td data-label="硬幣模組">50枚/1次</td>
              </tr>
              <tr>
                <th>辨識模組</th>
                <td data-label="紙鈔模組">支援辨識新台幣壹佰元、貳佰元、伍佰元、壹仟元、貳仟元紙鈔</td>
                <td data-label="硬幣模組">支援辨識新台幣壹元、伍元、拾元、貳拾元、伍拾元硬幣</td>
              </tr>
              <tr>
                <th>鈔箱數量</th>
                <td data-label="紙鈔模組">循環鈔箱x4</td>
                <td data-label="硬幣模組">循環幣盒x8</td>
              </tr>
              <tr>
                <th>面額設定</th>
                <td data-label="紙鈔模組">面額可彈性配置</td>
                <td data-label="硬幣模組">面額可彈性配置</td>
              </tr>
              <tr>
                <th>功能特色</th>
                <td data-label="紙鈔模組">取鈔閘門控制, 錯誤回復動畫顯示</td>
                <td data-label="硬幣模組">異物排除, 可由出口收集硬幣</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.spec-background {
  background-color: #F0F4F8;
  padding: 6rem 2rem;
}

.spec-container {
  max-width: 1400px;
  margin: 0 auto;
}

.spec-section {
  display: flex;
  align-items: center; /* Changed from flex-start to center */
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 15px 30px rgba(0, 82, 156, 0.08);
  overflow: hidden;
  margin-bottom: 5rem;
  gap: 2rem; /* Add gap between image and table */
}

.spec-section.reverse {
  flex-direction: row-reverse;
}

.spec-image {
  flex: 1;
  padding: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.spec-image img {
  max-width: 100%;
  height: auto;
  object-fit: contain;
}

.spec-table-container {
  flex: 1.5; /* Give more space to the table */
  padding: 3rem 4rem;
}

.spec-table-container h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: #005A9E;
  margin: 0;
}

.spec-table-container .subtitle {
  font-size: 1rem;
  font-weight: 600;
  color: #005A9E;
  opacity: 0.7;
  margin-bottom: 2rem;
  letter-spacing: 1px;
}

.spec-table {
  width: 100%;
  border-collapse: collapse;
}

.spec-table th, .spec-table td {
  padding: 1rem 1.2rem;
  text-align: left;
  border-bottom: 1px solid #E0E7FF;
  font-size: 0.95rem;
  vertical-align: middle;
}

.spec-table th {
  background-color: #F8F9FC;
  font-weight: 600;
  color: #333;
  width: 30%;
}

.pc-specs-table th {
  text-align: right;
}

.spec-table td {
  color: #555;
  line-height: 1.6;
}

.spec-table tr:last-child th,
.spec-table tr:last-child td {
  border-bottom: none;
}

/* Three Column Table */
.three-col-table thead {
  background-color: #005A9E;
}

.three-col-table thead th {
  color: white;
  font-weight: 600;
  background-color: transparent; /* Override default th background */
  text-align: center;
}

.three-col-table th:first-child {
    width: 25%;
}

.three-col-table tbody th {
    background-color: #F8F9FC;
    text-align: center;
}

.three-col-table td {
    text-align: center;
}

@media (max-width: 1024px) {
  .spec-section {
    flex-direction: column;
    gap: 0;
  }
  .spec-section.reverse {
    flex-direction: column;
  } 
  .spec-image {
    padding: 2rem;
  }
  .spec-table-container {
    padding: 2rem;
    width: 100%;
  }
}

@media (max-width: 768px) {
    .spec-table-container {
        padding: 1.5rem;
    }
    .spec-table th, .spec-table td {
        display: block;
        width: 100%;
        text-align: left !important;
    }
    .spec-table th {
        border-bottom: none;
        padding-bottom: 0.5rem;
    }
    .spec-table td {
        padding-top: 0;
    }
    .three-col-table thead {
        display: none;
    }
    .three-col-table td {
        border-top: 2px solid #005A9E; 
        margin-top: 1rem;
    }
    .three-col-table td::before {
        content: attr(data-label);
        font-weight: bold;
        display: block;
        margin-bottom: 0.5rem;
        color: #005A9E;
    }
}

</style>