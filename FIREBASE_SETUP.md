# Firebase Cloud Sync · Setup Guide

ใช้เวลา ~20-30 นาที · ทุกอย่างฟรี · ครอบครัวเปิดดูพร้อมกันได้ realtime

---

## Part A · ตั้ง Firebase Project

### A1. สร้าง Project
1. เปิด <https://console.firebase.google.com/>
2. กด **Add project** → ตั้งชื่อเช่น `family-finance` → Continue → Continue → **ปิด** Google Analytics (ไม่ต้องใช้) → Create project

### A2. เปิด Google Sign-in
1. ในเมนูซ้าย → **Build → Authentication** → กด **Get started**
2. แท็บ **Sign-in method** → เลือก **Google** → Enable → เลือก support email ของคุณ → Save

### A3. สร้าง Firestore Database
1. เมนูซ้าย → **Build → Firestore Database** → กด **Create database**
2. เลือก **Start in production mode** → Next
3. Location: เลือก **asia-southeast1 (Singapore)** ใกล้ที่สุด → Enable

### A4. ตั้ง Security Rules
1. ในหน้า Firestore → แท็บ **Rules**
2. ลบ rules เดิม วางอันนี้แทน:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Whitelist: เก็บ email ของสมาชิกครอบครัว (อ่านได้ทุกคนที่ login, เขียนผ่าน Console เท่านั้น)
       match /whitelist/{email} {
         allow read: if request.auth != null;
         allow write: if false;
       }
       // Family workspace: เฉพาะ email ใน whitelist เท่านั้นที่ read/write ได้
       match /families/{familyId} {
         allow read, write: if request.auth != null
           && exists(/databases/$(database)/documents/whitelist/$(request.auth.token.email));
       }
     }
   }
   ```
3. กด **Publish**

### A5. เพิ่มสมาชิกครอบครัวเข้า Whitelist
1. ในหน้า Firestore → แท็บ **Data**
2. กด **Start collection** → Collection ID: `whitelist` → Next
3. Document ID: ใส่ email สมาชิก เช่น `papa@gmail.com` (พิมพ์ตรง ๆ ทั้งอันรวม @gmail.com)
4. Add field: `name` (string) = `Papa`
5. Save
6. ทำซ้ำสำหรับสมาชิกคนอื่น (Mom, Son, ...) — กดปุ่ม **+ Add document** ใน collection `whitelist`

> ✅ เฉพาะ email ที่อยู่ใน whitelist เท่านั้นที่จะใช้ dashboard ได้ คนนอกแม้จะมี URL ก็เข้าไม่ได้

### A6. เพิ่ม Web App + คัดลอก Config
1. หน้า **Project Overview** (เมนูซ้ายบน) → กดไอคอน **`</>`** (Add app — Web)
2. App nickname: `Finance Dashboard` → กด **Register app** (ไม่ต้อง enable hosting ตอนนี้)
3. หน้าถัดมาจะเห็น **firebaseConfig** เช่น:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy....",
     authDomain: "family-finance-xxxx.firebaseapp.com",
     projectId: "family-finance-xxxx",
     storageBucket: "family-finance-xxxx.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef..."
   };
   ```
4. **คัดลอกค่าทั้ง 6 บรรทัด** ไว้ใช้ขั้นถัดไป

---

## Part B · ใส่ Config ลง Dashboard

1. เปิด `Expenditure & FCF dashboard.html` ด้วย text editor
2. ค้นหา `FIREBASE_CONFIG = {`
3. แทน `REPLACE_ME` ด้วยค่าจาก firebaseConfig ที่คัดลอกมา:
   ```js
   const FIREBASE_CONFIG = {
     apiKey:            "AIzaSy....",
     authDomain:        "family-finance-xxxx.firebaseapp.com",
     projectId:         "family-finance-xxxx",
     storageBucket:     "family-finance-xxxx.appspot.com",
     messagingSenderId: "1234567890",
     appId:             "1:1234567890:web:abcdef..."
   };
   ```
4. Save ไฟล์

> 🛡️ `apiKey` ของ Firebase **ปลอดภัยที่จะอยู่ในโค้ดสาธารณะ** เพราะ access ถูกควบคุมโดย security rules + whitelist เท่านั้น

---

## Part C · เอาขึ้น Web (ฟรี)

### ตัวเลือก C1 · GitHub Pages (แนะนำ)
1. สมัคร GitHub (ถ้ายังไม่มี) — <https://github.com/signup>
2. กด **New repository** → ชื่อ `family-finance` → **Public** (หรือ Private ก็ได้ถ้ามี GitHub Pro) → Create
3. ลาก `Expenditure & FCF dashboard.html` ลงในหน้า repo → Commit
4. **เปลี่ยนชื่อไฟล์เป็น `index.html`** (กดที่ไฟล์ → ไอคอนดินสอ → rename) เพื่อให้ Pages เปิดอัตโนมัติ
5. Settings (ใน repo) → **Pages** → Source: `Deploy from a branch` → Branch: `main` → `/ (root)` → Save
6. รอ ~1 นาที → จะได้ URL: `https://YOUR_USERNAME.github.io/family-finance/`
7. **เพิ่ม URL นี้เข้า Authorized domains** ใน Firebase:
   - Firebase Console → **Authentication → Settings → Authorized domains** → Add domain → ใส่ `YOUR_USERNAME.github.io` → Add

### ตัวเลือก C2 · Netlify (ง่ายกว่า, drag & drop)
1. สมัคร Netlify — <https://app.netlify.com/signup>
2. ลากโฟลเดอร์ที่มีไฟล์ HTML ลงในกรอบ **Deploy manually** → ได้ URL อัตโนมัติ
3. เพิ่ม domain ลง Firebase Authorized domains (ขั้นตอนเดียวกับ C1 ข้อ 7)

### ตัวเลือก C3 · Vercel
1. สมัคร Vercel + connect GitHub
2. Import repo → Deploy
3. เพิ่ม domain ลง Firebase Authorized domains

---

## Part D · ทดสอบใช้งาน

1. เปิด URL (เช่น `https://you.github.io/family-finance/`)
2. หน้าจะขึ้น login screen → กด **Sign in with Google**
3. เลือก Google account ที่อยู่ใน whitelist
4. ถ้า email ไม่อยู่ใน whitelist → จะถูกเตะออก พร้อม error message
5. ถ้าผ่าน → เห็น dashboard เหมือนเดิม แต่ data ตอนนี้อยู่ใน cloud

**ทดสอบ realtime sync:**
- เปิด URL บนสองเครื่อง (หรือ browser ต่างกัน) ด้วย account ที่อยู่ใน whitelist ทั้งคู่
- แก้ค่าในเครื่องหนึ่ง → อีกเครื่องจะ update ภายใน ~1 วินาที

---

## Part E · จัดการสมาชิกครอบครัวทีหลัง

- **เพิ่มคนใหม่:** Firebase Console → Firestore → collection `whitelist` → Add document → Document ID = email ของคนนั้น
- **เอาคนออก:** ลบ document นั้นทิ้ง
- **เปลี่ยน admin:** ใครก็ได้ที่เข้า Firebase Console ได้ (= owner ของ project)

---

## Part F · Backup & Migrate

- Dashboard มีปุ่ม **⤓ Export** อยู่ — กด download JSON เก็บไว้เป็น backup
- ถ้าวันไหน Firebase พัง / อยากย้าย provider → ใช้ปุ่ม **⤒ Import** โหลดกลับเข้า dashboard ได้

---

## Free Tier Limits (เหลือเฟือสำหรับครอบครัว)

| ทรัพยากร | Free quota | การใช้จริงของครอบครัว 5 คน |
|---|---|---|
| Firestore reads | 50,000 / วัน | ~200 (เปิดดูคนละ 40 ครั้ง) |
| Firestore writes | 20,000 / วัน | ~50 (กรอกค่าวันละ 10 ครั้ง) |
| Firestore storage | 1 GB | ~10 KB (state ทั้งหมด) |
| Auth users | unlimited | 5 |
| Bandwidth | 10 GB/เดือน | < 100 MB |

> ❤️ Quota ทั้งหมดเลื่อนเที่ยงคืน UTC ทุกวัน · เกิน quota ก็แค่ rate-limit ไม่เก็บเงิน

---

## Troubleshooting

| อาการ | สาเหตุ / วิธีแก้ |
|---|---|
| `auth/unauthorized-domain` | Domain ยังไม่ได้เพิ่มใน Firebase Authorized domains (Part C ข้อ 7) |
| `Email ยังไม่ได้รับอนุญาต` | Email ยังไม่ได้เพิ่มใน collection `whitelist` (Part A5) |
| `Missing or insufficient permissions` | Security rules ผิด → ตรวจอีกครั้งใน Part A4 |
| กราฟไม่ขึ้นหลัง sign-in | F12 → Console → ดู error · ส่วนใหญ่คือ Firestore rules ไม่อนุญาต read |
| Sync ช้า > 5 วินาที | Network ไม่ดี · Firestore จะ retry อัตโนมัติ |
