# บอทข่าวเช้าใน LINE ☕

ติดตามเว็บที่คุณชอบผ่านบอท LINE ทุกเช้า **08:30 น. เวลาไทย** จะเป็นกีฬา วิทยาศาสตร์ ท่องเที่ยว หรือหัวข้ออื่นก็ได้ ขอให้เว็บมีฟีด **RSS หรือ Atom** บอทส่งได้ทั้งกลุ่มและแชตส่วนตัว ปัดเลือกหมวดแล้วแตะพาดหัวเพื่อเปิดเว็บต้นทาง

ในไฟล์มีเว็บและหมวด **SEO / Search / AI** ให้ลองติดตั้งก่อน คุณเปลี่ยนแหล่งข่าวหรือตั้งชื่อหมวดเองได้

**[เริ่มติดตั้ง](#เริ่มติดตั้ง)** · **[ดาวน์โหลดไฟล์บอท](https://github.com/papayiw-git/line-news-bot/releases/latest/download/line-news-bot.mjs)** · [เพิ่มหรือเปลี่ยนเว็บข่าว](#เพิ่มเว็บข่าวของคุณ) · [ดูตัวอย่างการ์ด](#5-เลือกแชตและลองรับข่าว) · [เปิดอ่านโค้ด](./line-news-bot.mjs)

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

   ![ตัวอย่างแชต PAPAYIW Morning Brief พร้อมรูปโปรไฟล์และการ์ดข่าว SEO Search และ AI](./docs/images/papayiw-line-carousel-example.png)

   ภาพตัดเฉพาะส่วนแชตจากสื่อสาธิต PAPAYIW Morning Brief เพื่อให้เห็นชื่อแชต รูปโปรไฟล์ และการ์ดแบบปัดดู จำนวนพาดหัวในไฟล์บอทรุ่นนี้ขึ้นอยู่กับฟีดที่ตั้งไว้และแสดงสูงสุด 3 ข่าวต่อหมวด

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

เปิด **Cloudflare → Worker ของคุณ → Edit code** แล้วหา `const feeds = [` ที่ต้นไฟล์ ใน [ไฟล์บอทบน GitHub](./line-news-bot.mjs#L2-L6) อยู่ **บรรทัด 2–6** หนึ่งบรรทัดในรายการแทนหนึ่งฟีดข่าว

### เลือก URL ของฟีด

1. เปิดเว็บที่อยากติดตาม มองหาลิงก์ **RSS**, **Atom** หรือ **Feed** ในหน้า Blog หรือท้ายเว็บ เลือกฟีดของหมวดที่อยากอ่าน ถ้าเว็บมีหลายฟีด
2. คัดลอกลิงก์ฟีดแบบเต็ม เริ่มด้วย `https://` แล้วลองเปิดในเบราว์เซอร์ ฟีดควรเปิดได้โดยไม่ต้องล็อกอิน มีรายการหลายบทความพร้อมพาดหัว ลิงก์ และวันที่ ในมุมมองโค้ดมักเห็น `<rss>` กับ `<item>` หรือ `<feed>` กับ `<entry>`
3. ถ้าหาลิงก์ไม่เจอและเว็บใช้ WordPress ลองต่อท้าย `/feed/` หลัง URL หน้าบล็อก เช่น `https://wordpress.org/news/feed/` แล้วลองเปิดดูอีกครั้ง เว็บที่ไม่มีฟีดสาธารณะจะใช้กับไฟล์บอทรุ่นนี้ไม่ได้ [คู่มือฟีดของ WordPress](https://developer.wordpress.org/advanced-administration/wordpress/feeds/)

### เพิ่ม แก้ หรือลบเว็บ

| ต้องการทำอะไร | แก้ตรงไหน |
| --- | --- |
| เพิ่มเว็บ | เพิ่มบรรทัดใหม่ใน `feeds` ก่อน `];` ให้แต่ละบรรทัดลงท้ายด้วยลูกน้ำ `,` |
| แก้เว็บเดิม | เปลี่ยนค่าระหว่างเครื่องหมายคำพูดของ `name` (ชื่อที่แสดง), `url` (ลิงก์ฟีด) หรือ `category` (ชื่อหมวดที่กำหนดใน `colors`) |
| ลบเว็บ | ลบทั้งบรรทัดของเว็บนั้น ตั้งแต่ `{` ถึง `},` และเก็บ `const feeds = [` กับ `];` ไว้ |

#### ตั้งหมวดของคุณเอง

แก้ `const colors` ที่ [บรรทัด 8](./line-news-bot.mjs#L8) เพื่อกำหนดชื่อและสีหัวการ์ด แล้วใช้ชื่อเดียวกันใน `category` ของฟีด ตัวอย่างชุดเว็บสำหรับติดตามกีฬาและวิทยาศาสตร์ สามารถใช้แทนส่วน `feeds` และ `colors` ที่ต้นไฟล์ได้ [ฟีดกีฬา BBC](https://support.bbc.co.uk/platform/feeds/SportFeeds.htm) · [ฟีดข่าว NASA](https://www.nasa.gov/rss-feeds/)

```js
const feeds = [
  { category: "กีฬา", name: "BBC Sport", url: "https://feeds.bbci.co.uk/sport/rss.xml" },
  { category: "วิทยาศาสตร์", name: "NASA", url: "https://www.nasa.gov/news-release/feed/" },
];

const colors = { "กีฬา": "#166534", "วิทยาศาสตร์": "#1D4ED8" };
```

ชื่อหมวดต้องตรงกันทั้ง `feeds` และ `colors` ถ้าเปลี่ยนหมวดแล้วอยากให้ข้อความแจ้งเตือนตรงกับการ์ด ให้ค้นหา `altText` ที่ [บรรทัด 83](./line-news-bot.mjs#L83) ของไฟล์เดิม แล้วเปลี่ยนข้อความเป็นชื่อหมวดใหม่ เช่น `ข่าวเช้า · กีฬา / วิทยาศาสตร์`

เสร็จแล้วกด **Deploy** และพิมพ์ **ข่าววันนี้** ใน LINE บอทเลือกเฉพาะพาดหัวที่เผยแพร่หรืออัปเดตใน 24 ชั่วโมงล่าสุด สูงสุด 3 ข่าวต่อหมวด ถ้าเว็บที่เพิ่มยังไม่ขึ้น ให้ตรวจวันที่ในฟีดและดูว่าข่าวจากเว็บอื่นในหมวดเดียวกันใหม่กว่าหรือไม่

## ถ้าติดตรงไหน

- **Verify ไม่ผ่าน** เช็กว่า URL ขึ้นต้นด้วย `https://` ลงท้ายด้วย `/webhook` และ `LINE_SECRET` มาจากช่อง LINE เดียวกัน
- **พิมพ์รหัสห้องแล้วไม่ตอบ** เช็ก **Use webhook** และ `LINE_TOKEN` คำสั่งนี้ใช้ได้ก่อนตั้ง `TARGET_ID` เท่านั้น หากจะเปลี่ยนห้อง ให้ลบ `TARGET_ID` แล้ว Deploy ก่อนขอรหัสจากห้องใหม่
- **พิมพ์ข่าววันนี้ได้ แต่ข่าวตามเวลาไม่มา** เช็ก **Cron triggers** และโควตาข้อความของ LINE OA

[ตั้งรูปโปรไฟล์ รูปปก และชื่อกลุ่ม](./docs/line-appearance.md) · [โพสต์ Facebook พร้อมคอมเมนต์แรก](./docs/facebook-copy.md) · [ตัวอย่างระบบส่งลิงก์ใน Messenger](./docs/facebook-messenger.md)

หากแจกไฟล์ต่อ ให้เก็บข้อความสิทธิ์ของไลบรารีอ่าน XML ที่อยู่ในไฟล์ไว้ด้วย
