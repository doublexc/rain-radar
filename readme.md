# 🌧️ เรดาร์เตือนฝนหนองแขม & ฝนมาหรือยัง? (Rain Radar)

เว็บแอปพลิเคชันติดตามกลุ่มฝนและประเมินโอกาสที่ฝนจะตกถึงตำแหน่งของคุณแบบเรียลไทม์ จากภาพเรดาร์ตรวจจับฝนแอนิเมชัน (GIF) ของกรมอุตุนิยมวิทยา / กทม. ออกแบบมาให้ทำงานเป็น **Static Web (GitHub Pages)** ได้ 100% ด้วย Vanilla HTML/CSS/JavaScript โดยไม่ต้องใช้เซิร์ฟเวอร์ Backend

![License](https://img.shields.io/badge/license-MIT-blue.png)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white.png)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black.png)

---

## ✨ โหมดการใช้งาน (Modes & Features)

### 1. หน้าหลัก (`index.html`) — เรดาร์เตือนฝนหนองแขม (วงรัศมีเตือนภัย)
* 📡 **Real-time Nong Khaem Radar:** ดึงภาพเรดาร์หนองแขมแบบเรียลไทม์ (GIF วน 50 นาทีล่าสุด, รัศมีตรวจวัด ~120 กม.) พร้อมระบบ **Proxy Fallback** และปุ่มรีเฟรชภาพล่าสุด
* 📍 **Flexible Pinning:** ปักหมุดตำแหน่งของคุณได้ 3 วิธี — ดึงพิกัดจาก **GPS**, แตะเลือกบนแผนที่โดยตรง, หรือกรอกพิกัดเอง (รองรับทั้ง **ละติจูด/ลองจิจูด** และ **Pixel X, Y**)
* 🎯 **Warning Radius Rings:** แสดงวงรัศมีเตือนภัยรอบตำแหน่งผู้ใช้ 3 ระดับ ได้แก่ **5 กม.** (แดง), **10 กม.** (ส้ม), และ **20 กม.** (เหลือง) บนเลเยอร์ `<canvas>` โปร่งใสทับภาพ GIF เคลื่อนไหว

### 2. โหมดคำนวณ (`manual.html`) — ฝนมาหรือยัง? (Step-by-Step 6 ขั้นตอน)
* 📡 **Auto-Fallback & Reload:** ดึงภาพเรดาร์อัตโนมัติพร้อมสลับแหล่งสำรอง (**หนองแขม → หนองจอก → กทม. → อัปโหลดไฟล์ GIF จากเครื่อง**) และปุ่ม **🔄 โหลดภาพเรดาร์ใหม่** โดยไม่ต้องรีเฟรชทั้งหน้า
* 🧭 **6-Step Wizard:**
  1. **โหลดภาพเรดาร์:** ดึงภาพ GIF เคลื่อนไหวล่าสุด (11 เฟรม ย้อนหลังประมาณ 50 นาที)
  2. **ระบุจุดผู้ใช้ (📍):** แตะบนแผนที่หรือกรอกพิกัด Pixel เพื่อปักหมุดตำแหน่งของคุณ
  3. **ระบุทิศทางฝน (↗️):** ลากลูกศรบนภาพเพื่อระบุทิศทางกลุ่มเมฆฝน
  4. **ติดตามตำแหน่งฝน (A → B):** แตะจุดฝนในเฟรมเก่า (จุด A) และเฟรมปัจจุบัน (จุด B) เพื่อหาความเร็วเคลื่อนตัว
  5. **ระบุความแรง:** เลือกสีหลักของกลุ่มฝน (เขียว = เบา, เหลือง = ปานกลาง, แดง = หนัก)
  6. **แสดงผลลัพธ์:** ประมวลผลออกมาเป็น **% โอกาสที่ฝนจะตกถึงคุณ** และ **เวลาคาดการณ์ (นาที)**
* 🧮 **Vector Math & Direction Check:** คำนวณความเร็วการเคลื่อนตัวของฝน (`px/min`) และเปรียบเทียบทิศทางกับตำแหน่งผู้ใช้ด้วย **Dot Product Alignment** ร่วมกับ Heuristic Scoring Model พร้อมแจ้งเตือนชัดเจนเมื่อกลุ่มฝนกำลังเคลื่อนที่ออกห่าง

---

## 🏗️ แหล่งข้อมูลภาพเรดาร์ (Radar Sources & Fallback)

ระบบจะพยายามดึงข้อมูลเรียลไทม์ (พร้อม Proxy Fallback) เรียงตามลำดับดังนี้:

1. **กรมอุตุนิยมวิทยา (สถานีหนองแขม):** `pic_bmankLoop.gif` *(หลัก — ใช้ในทั้ง `index.html` และ `manual.html`)*
2. **กรมอุตุนิยมวิทยา (สถานีหนองจอก):** `pic_bmanjLoop.gif` *(สำรอง 1 — `manual.html`)*
3. **สำนักการระบายน้ำ กทม.:** `nkradar.gif` *(สำรอง 2 — `manual.html`)*
4. **Local File Upload:** อัปโหลดไฟล์ GIF จากเครื่องผู้ใช้ *(กรณีเซิร์ฟเวอร์ภายนอกไม่สามารถเชื่อมต่อได้ — `manual.html`)*

---

## 📁 โครงสร้างไฟล์ (Project Structure)

```text
.
├── index.html   # หน้าหลัก: เรดาร์เตือนฝนหนองแขม พร้อมวงรัศมีเตือนภัย 5 / 10 / 20 กม. และ GPS
├── manual.html  # โหมดคำนวณ: ประเมินโอกาสและเวลาฝนตกถึงแบบ Step-by-Step 6 ขั้นตอน
└── readme.md    # เอกสารแนะนำโปรเจกต์และการใช้งาน
```

---

## 🚀 วิธีนำไปใช้งาน (Deployment)

เนื่องจากโปรเจกต์นี้เป็น Vanilla HTML/CSS/JavaScript ล้วน ไม่ต้องมีขั้นตอน Build Process:

1. **Clone Repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/rain-radar.git
   cd rain-radar
   ```

2. **เปิดใช้งานบน Local:**
   เปิดไฟล์ `index.html` (หรือ `manual.html`) ผ่าน Web Browser ได้ทันที
   *(หมายเหตุ: ฟีเจอร์ GPS ของเบราว์เซอร์ต้องเปิดผ่าน HTTPS หรือ localhost / GitHub Pages)*

3. **Deploy ขึ้น GitHub Pages:**
   * ไปที่ Repository **Settings** > **Pages**
   * เลือก Source เป็น `main` branch / `root` folder
   * กด **Save** ระบบจะสร้าง URL เว็บพร้อมใช้งานให้อัตโนมัติ

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
