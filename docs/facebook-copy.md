# ตัวโพสต์ Facebook

ป้ายยาไอเดียแก้ขี้เกียจไล่เปิดเว็บข่าวตอนเช้าครับ 😆 ให้บอทดึงลิงก์ข่าวใหม่ ๆ จากเว็บโปรดอย่าง Search Engine Journal, Google Search Blog และ Hugging Face แล้วรวมพาดหัวเป็น Flex Message แบบปัดดูได้ (Carousel) แยกหมวด SEO / Search / AI ส่งเข้ากลุ่ม LINE หรือแชตส่วนตัวทุกเช้า 08:30 น. อยากเพิ่มเว็บไหนก็ใส่ลิงก์ฟีดข่าวของเว็บนั้นเพิ่มได้ครับ

ตื่นมาก็กดเลือกอ่านข่าวที่สนใจในแชตได้เลย พอกดปุ๊บจะเด้งไปยังหน้าข่าวต้นทางทันที ไม่ต้องเปิดหลายเว็บให้วุ่นวาย ใครอยากมีตัวช่วยแบบนี้ไว้ใช้เองบ้าง?

ขั้นตอนคร่าว ๆ อยู่ในคอมเมนต์แรก 👇

#Automation #LineBot #SEO #AI #TechIdea #DigitalMarketing #LineMessagingAPI #WorkSmart

## คอมเมนต์แรก

📌 เปิด GitHub แล้วค้น **papayiw-git/line-news-bot** เลือกผลลัพธ์ชื่อเดียวกัน แล้วกด **ดาวน์โหลดไฟล์บอท** ที่หน้าแรก มีคู่มือภาษาไทยให้เปิดดูตามได้ครับ ☕

1️⃣ **สร้างบัญชี LINE ให้บอท**  
เข้า LINE Official Account Manager → สร้างบัญชี แล้วเลือกบัญชีที่เพิ่งสร้าง → Settings → Messaging API → Enable Messaging API เลือกหรือสร้าง Provider ตามที่หน้าจอถาม

2️⃣ **วางโค้ดบน Cloudflare**  
เข้า Workers & Pages → Create application → Hello World → Deploy จากนั้นกด Edit code คัดลอกโค้ดทั้งไฟล์ไปวางแทนโค้ดเดิม แล้วกด Deploy อีกครั้ง เก็บลิงก์ที่ลงท้ายด้วย workers.dev ไว้ใช้ในข้อ 4

3️⃣ **เพิ่มคีย์ LINE ให้ Worker**  
เปิด LINE Developers Console → เลือกช่องของบอท ส่วน Cloudflare ให้เปิด Worker → Settings → Variables and Secrets → Add แล้วเลือกชนิด Secret

- ตั้งชื่อ LINE_SECRET แล้ววางค่าจาก LINE ที่ Basic settings → Channel secret
- ตั้งชื่อ LINE_TOKEN แล้ววางค่าจาก LINE ที่ Messaging API → Channel access token (long-lived) → Issue

ใส่ครบแล้วกด Deploy

4️⃣ **ใส่ Webhook แล้วเลือกห้องรับข่าว**  
กลับไปที่ LINE Developers Console → Messaging API → Webhook URL → Edit วางลิงก์ Worker แล้วเติม /webhook ต่อท้าย กด Update → Verify พอขึ้น Success ให้เปิด Use webhook

เพิ่มบอทเป็นเพื่อน ถ้าจะรับในกลุ่ม ให้เปิด Allow bot to join group chats แล้วเชิญบอทเข้ากลุ่ม พิมพ์ **รหัสห้อง** ในแชตที่เลือก นำรหัสที่บอทตอบไปเพิ่มเป็น Secret ใน Cloudflare ชื่อ TARGET_ID แล้วกด Deploy

5️⃣ **ลองส่งข่าวและตั้งเวลาทุกเช้า**  
พิมพ์ **ข่าววันนี้** ในแชตเดิมเพื่อลองรับการ์ด จากนั้นไปที่ Worker → Settings → Triggers → Cron Triggers เพิ่มตารางเวลา `30 1 * * *` เพื่อส่งทุกเช้า **08:30 น. เวลาไทย**
