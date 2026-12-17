MyFit Coach V3 — PWA

ติดตั้ง:
1) แตกไฟล์ ZIP
2) อัปโหลดโฟลเดอร์นี้ไปยัง static hosting ที่รองรับ HTTPS (เช่น GitHub Pages หรือ Netlify)
3) เปิด URL บนโทรศัพท์ แล้วเลือก Add to Home Screen / Install App

หากเปิด index.html ตรง ๆ จะใช้งานหน้าเว็บได้ แต่การติดตั้ง PWA และ Service Worker ต้องใช้ HTTPS หรือ localhost

ฟีเจอร์:
- UI ใหม่ 4 แท็บ: หน้าหลัก, โปรแกรมฝึก, ความก้าวหน้า, AI Coach
- Progress ring, workout cards, exercise checklists และ rest timer
- บันทึกน้ำหนักตัว/อาการข้อเท้า/หมายเหตุ
- ประเมินความรู้สึกต่อท่า: ง่าย/พอดี/หนัก
- สรุปคัดลอกไป ChatGPT, Export/Import JSON
- พยายามอ่านข้อมูลเดิมจาก localStorage keys myfitcoach_v2 / myfitcoach_v1
- เปลี่ยนชื่อ cache เป็น myfit-coach-v3 เพื่อช่วยอัปเดต PWA

หมายเหตุ:
ข้อมูลอยู่ใน localStorage ของเบราว์เซอร์/อุปกรณ์นั้น ๆ ควร Export JSON จากเวอร์ชันเดิมก่อนย้ายอุปกรณ์หรือโดเมน
ลิงก์วิธีทำท่าเป็น YouTube Search ไม่ใช่วิดีโอที่ผ่านการตรวจสอบโดยผู้เชี่ยวชาญ
โปรแกรมนี้เป็นเครื่องมือบันทึกการฝึก ไม่ใช่คำแนะนำทางการแพทย์
