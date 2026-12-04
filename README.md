# บอทข่าวเช้าใน LINE ☕

ตั้งบอทของคุณให้ส่งข่าวเข้ากลุ่ม LINE หรือแชตส่วนตัวทุกเช้า **08:30 น. เวลาไทย** ปัดดูหมวด SEO / Search / AI แล้วแตะพาดหัวเพื่ออ่านต่อบนเว็บต้นทาง

**[เริ่มติดตั้ง](#เริ่มติดตั้ง)** · **[ดาวน์โหลดไฟล์บอท](https://github.com/papayiw-git/line-news-bot/releases/latest/download/line-news-bot.mjs)** · [เปิดอ่านโค้ด](./line-news-bot.mjs)

## เริ่มติดตั้ง

เตรียมบัญชี LINE และ Cloudflare ใช้แผนฟรีของทั้งสองบริการตั้ง Webhook ได้โดยไม่ต้องใส่บัตร เปิดหน้านี้คู่กับ LINE Official Account Manager และ Cloudflare Dashboard แล้วทำตามทีละขั้น ภาพประกอบมาจากหน้าตั้งค่าสาธิตที่ปิดข้อมูลสำคัญไว้

### 1. สร้าง LINE Official Account

1. เข้า [LINE Official Account Manager](https://manager.line.biz/) เลือก **บัญชี → สร้างใหม่** หากระบบถามประเภท ให้เลือก **บัญชีทั่วไป**
2. กรอกชื่อบัญชี **อีเมล** ประเทศ และประเภทธุรกิจตามฟอร์ม **อีเมลเป็นช่องบังคับ** ให้ใช้อีเมลที่คุณเข้าถึงได้ อ่านข้อกำหนดแล้วกด **ตกลง**
3. ในหน้า **ตรวจสอบรายละเอียด** กด **เสร็จสิ้น** แล้วเลือก **ไป LINE Official Account Manager** หากระบบแสดงข้อตกลงเกี่ยวกับการใช้ข้อมูล ให้อ่านก่อนกดยอมรับ ผ่านหน้าต้อนรับด้วย **ต่อไป → ไปหน้าหลัก**
4. เปิด **ตั้งค่า → Messaging API → ใช้ Messaging API** เลือกหรือสร้างโพรไวเดอร์ อ่านเงื่อนไขแล้วกด **ยอมรับ**
5. หากมีหน้ากรอก URL นโยบายความเป็นส่วนตัวและข้อกำหนดการใช้บริการ ช่องที่เขียนว่า **ไม่ระบุก็ได้** สามารถเว้นว่างได้ กด **ตกลง** จากนั้นตรวจชื่อบัญชีกับโพรไวเดอร์แล้วกด **ตกลง** อีกครั้ง เมื่อสถานะขึ้น **กำลังใช้งาน** จึงไปขั้นถัดไป [คู่มือ LINE Developers](https://developers.line.biz/en/docs/messaging-api/getting-started/)

### 2. สร้าง Worker และวางโค้ด

1. เข้า [Cloudflare Dashboard](https://dash.cloudflare.com/) เลือก **Compute → Workers & Pages → Create application → Start with Hello World!** ตั้งชื่อ Worker แล้วกด **Deploy**
2. เปิด Worker ที่สร้างแล้ว กด **Edit code** เปิดไฟล์ `line-news-bot.mjs` ที่ดาวน์โหลดด้วยโปรแกรมอ่านข้อความ แล้วคัดลอกทั้งไฟล์ไปวางแทนโค้ดใน `worker.js` กด **Deploy** อีกครั้ง
3. กด **Visit** หรือคัดลอก URL `workers.dev` จากหน้า **Overview** เก็บไว้ใช้ในขั้นที่ 4

   ![ปุ่ม Visit และ Deploy ในตัวแก้โค้ด Cloudflare](./docs/images/cloudflare-editor-deploy.jpg)

### 3. ใส่คีย์ LINE ใน Cloudflare

1. เปิด [LINE Developers Console](https://developers.line.biz/console/) เลือกโพรไวเดอร์และช่องของ OA ที่เพิ่งตั้งค่า
2. เปิด **Basic settings → Channel secret** สำหรับคีย์ `LINE_SECRET` จากนั้นเปิด **Messaging API → Channel access token (long-lived)** กด **Issue** หากยังไม่มีโทเคน แล้วใช้ค่าสำหรับ `LINE_TOKEN`
3. กลับไปที่ Cloudflare เปิด **Worker → Settings → Runtime variables and secrets → Add variable** ในเมนูด้านขวามีลิงก์ **Variables and secrets**

   ![เมนูด้านขวาแสดง Variables and secrets](./docs/images/cf-settings-nav.jpg)

4. เลือก **Production** ใส่ชื่อในช่อง **Key** วางค่าจริงใน **Value** ติ๊ก **Secret** ทำให้ครบทั้งสองค่า แล้วกด **Add 1 variable and deploy** หรือ **Add 2 variables and deploy** ตามจำนวนที่กรอก

   | Key | ค่าที่ใช้ |
   | --- | --- |
   | `LINE_SECRET` | **Channel secret** ในแท็บ **Basic settings** |
   | `LINE_TOKEN` | **Channel access token (long-lived)** ในแท็บ **Messaging API** |

   ![ฟอร์มเพิ่ม Secret พร้อมช่อง Key และ Value](./docs/images/cloudflare-add-secret.jpg)

5. ตรวจว่าทั้งสองแถวขึ้น **Secret** และ **Value encrypted** เก็บคีย์จริงไว้ใน Cloudflare [เอกสาร Cloudflare Secrets](https://developers.cloudflare.com/workers/configuration/secrets/#via-the-dashboard)

   ![สถานะ Value encrypted ของคีย์ LINE ทั้งสองค่า](./docs/images/cf-demo-encrypted-secrets.jpg)

### 4. เชื่อม Webhook

1. กลับไปที่ LINE Developers Console แล้วเปิด **Messaging API → Webhook URL → Edit** ใช้ URL ของ Worker จากขั้นที่ 2 แล้วเติม `/webhook` ต่อท้าย เช่น `https://my-news.example.workers.dev/webhook` กด **Update**

   ![ช่อง Webhook URL และปุ่ม Update](./docs/images/line-webhook-edit-empty.jpg)

2. กด **Verify** เมื่อขึ้น **Success** ให้กด **OK** แล้วเปิด **Use webhook** [คู่มือตั้ง Webhook ของ LINE](https://developers.line.biz/en/docs/messaging-api/building-bot/)

   ![ผล Verify ว่า Success](./docs/images/line-webhook-verify-success.jpg)

   ![สวิตช์ Use webhook ที่เปิดแล้ว](./docs/images/line-webhook-enabled.jpg)

### 5. เลือกแชตและลองรับข่าว

1. เพิ่มบอทเป็นเพื่อนโดยสแกน QR ในแท็บ **Messaging API** ถ้าจะรับข่าวในกลุ่ม ให้เปิด **Allow bot to join group chats** แล้วเชิญบอทเข้ากลุ่ม LINE อนุญาตให้มี OA หนึ่งบัญชีต่อกลุ่ม [คู่มือ LINE สำหรับกลุ่ม](https://developers.line.biz/en/docs/messaging-api/group-chats/)
2. พิมพ์ **รหัสห้อง** ในแชตที่จะรับข่าว แล้วคัดลอกเฉพาะรหัสที่บอทตอบกลับ
3. ใน Cloudflare กลับไปที่ **Runtime variables and secrets → Add variable** เลือก **Production** ใส่ `TARGET_ID` ในช่อง **Key** วางรหัสใน **Value** ติ๊ก **Secret** แล้วกด **Add 1 variable and deploy**

   ![Cloudflare แสดง TARGET_ID เป็น Secret](./docs/images/cf-demo-target-encrypted.jpg)

4. พิมพ์ **ข่าววันนี้** ในแชตเดิม แล้วแตะพาดหัวเพื่อทดสอบว่าเปิดบทความต้นทางได้

ถ้ามีข้อความตอบกลับทั่วไปมาคู่กับการ์ด ให้ไปที่ **LINE Official Account Manager → ตั้งค่า → ตั้งค่าการตอบกลับ** แล้วปิด **ข้อความตอบกลับอัตโนมัติ** โดยเปิด **Webhook** ไว้

### 6. ตั้งเวลาส่งทุกเช้า

1. ใน Cloudflare เปิด **Worker → Settings → Trigger events → Cron triggers** แล้วกด **Add**
2. เลือกแท็บ **Cron expression** ใส่ `30 1 * * *` แล้วกด **Add** ตารางนี้รันทุกวันเวลา **01:30 UTC** หรือ **08:30 น. เวลาไทย** การตั้งเวลาอาจใช้เวลาถึง 15 นาทีจึงมีผล [เอกสาร Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/)

   ![ช่อง Cron expression และเวลา 01:30 UTC](./docs/images/cloudflare-cron-expression.jpg)

## ค่าใช้จ่ายและโควตา

LINE OA แผนฟรีในไทยมี **300 ข้อความต่อเดือน** ข่าวที่ส่งอัตโนมัตินับตามจำนวนผู้รับ เช่น ส่ง 1 ชุดถึง 5 คน ใช้ 5 ข้อความ ถ้าส่งวันละครั้งตลอด 30 วัน ใช้ 150 ข้อความ คำสั่ง **รหัสห้อง** และ **ข่าววันนี้** ใช้ Reply API ซึ่งไม่นับรวมในโควตาส่ง 300 ข้อความ [แพ็กเกจ LINE OA ไทย](https://lineforbusiness.com/th/service/line-oa-features) · [วิธีนับข้อความ](https://developers.line.biz/en/docs/messaging-api/pricing/)

LINE ไทยประกาศปรับการให้บริการ Reply API ตั้งแต่ **1 ก.พ. 2570** ผ่าน Agency Partner โดยมีโควตาตอบฟรี 25,000 ข้อความต่อเดือน ตรวจรายละเอียดการลงทะเบียนในประกาศก่อนใช้หลังวันนั้น [ประกาศ LINE ไทย](https://lineforbusiness.com/th/news/20261030)

Cloudflare Workers Free รองรับ Webhook และตั้ง Cron ได้ มีโควตา 100,000 คำขอต่อวันและ 5 Cron Triggers ต่อบัญชี [Cloudflare Workers Free](https://www.cloudflare.com/products/workers/) · [ข้อจำกัด Workers](https://developers.cloudflare.com/workers/platform/limits/)

## เพิ่มเว็บข่าวของคุณ

เปิด **Edit code** แล้วดูรายการ `feeds` ต้นไฟล์ ใส่ชื่อเว็บใน `name` URL ฟีด **RSS หรือ Atom** ใน `url` แล้วกำหนด `category` เป็น `SEO`, `Search` หรือ `AI` กด **Deploy** เมื่อแก้เสร็จ

ไฟล์บอทรุ่นนี้มีตัวอย่าง Search Engine Journal, Google Search Blog และ Hugging Face โดยดึงข่าวที่เผยแพร่หรืออัปเดตใน 24 ชั่วโมงล่าสุด สูงสุดหมวดละ 3 ข่าว

## ถ้าติดตรงไหน

- **Verify ไม่ผ่าน** เช็กว่า URL ขึ้นต้นด้วย `https://` ลงท้ายด้วย `/webhook` และ `LINE_SECRET` มาจากช่อง LINE เดียวกัน
- **พิมพ์รหัสห้องแล้วไม่ตอบ** เช็ก **Use webhook** และ `LINE_TOKEN` คำสั่งนี้ใช้ได้ก่อนตั้ง `TARGET_ID` เท่านั้น หากจะเปลี่ยนห้อง ให้ลบ `TARGET_ID` แล้ว Deploy ก่อนขอรหัสจากห้องใหม่
- **พิมพ์ข่าววันนี้ได้ แต่ข่าวตามเวลาไม่มา** เช็ก **Cron triggers** และโควตาข้อความของ LINE OA

[ตั้งรูปโปรไฟล์ รูปปก และชื่อกลุ่ม](./docs/line-appearance.md) · [โพสต์ Facebook พร้อมคอมเมนต์แรก](./docs/facebook-copy.md) · [ตัวอย่างระบบส่งลิงก์ใน Messenger](./docs/facebook-messenger.md)

หากแจกไฟล์ต่อ ให้เก็บข้อความสิทธิ์ของไลบรารีอ่าน XML ที่อยู่ในไฟล์ไว้ด้วย
