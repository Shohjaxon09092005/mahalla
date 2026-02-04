# Mahalla sayti uchun backend arxitekturasi va kerakli maʼlumotlar

Quyidagi hujjat mavjud React frontendni tahlil qiladi va saytni toʻliq dinamik qilish uchun backend tarafda qanday arxitektura, datalar va logikalar kerak bo‘lishini tavsiya qiladi.

## 1. Frontend tahlili (hozirgi statik qismlar)

Frontend hozirda hardcoded (statik) maʼlumotlar bilan ishlayapti. Dinamik qilish uchun quyidagi sahifa va komponentlar backenddan maʼlumot olishga moslashtiriladi:

- **Bosh sahifa (Home)**
  - Hero matni.
  - So‘nggi yangiliklar (3 ta).
  - So‘nggi tadbirlar (3 ta).
  - “Mahalla yettiligi” bloklari.
  - Rais profili.

- **Yangiliklar (Yangiliklar)**
  - Yangiliklar roʻyxati (pagination bilan).
  - Yangilik detail sahifasi (NewsAbout).
  - Ko‘rishlar (views) va sanalar.

- **Tadbirlar (Tadbirlar)**
  - Tadbirlar roʻyxati (pagination bilan).
  - Tadbir detail sahifasi (NewsAbout bilan umumiy modeldan ishlashi mumkin).

- **Mahalla haqida (MahallaAbout)**
  - Tarixiy matn, bo‘limlar bo‘yicha kontent.
  - “Ommabop havolalar” roʻyxati.

- **Rahbariyat (Rahbariyat)**
  - Rahbarlar roʻyxati (ism, lavozim, telefon, qabul kuni, email, rasm).

- **Hujjatlar (Hujjatlar)**
  - Hujjatlar roʻyxati yoki bitta hujjat kontenti.
  - Hujjatga tegishli metadata (raqam, sana, shahar, PDF fayl).
  - “Ommabop havolalar”.

- **Bog‘lanish (Contact)**
  - Murojaat/izoh yuborish formasi.
  - Telefon, email, manzil, Google Map koordinatalari.

- **Header/Footer**
  - Ijtimoiy tarmoq linklari.
  - Kontaktlar, email, manzil, agentlik nomi.

## 2. Tavsiya etilgan backend arxitekturasi

### 2.1. Texnologik stack (tavsiya)

- **Backend**: Node.js (Express yoki NestJS).
- **Maʼlumotlar bazasi**: PostgreSQL (kuchli relatsion model).
- **Kesh**: Redis (news/tadbirlar roʻyxati uchun).
- **Fayl storage**: S3 compatible (MinIO, AWS S3) yoki lokal upload.
- **Admin panel**: alohida admin UI (React Admin yoki custom).

### 2.2. Modulga bo‘lingan arxitektura

- **Content Service**: yangiliklar, tadbirlar, hujjatlar, sahifalar matni.
- **Organization Service**: rahbariyat, mahalla yettiligi rollari, rais profili.
- **Settings Service**: header/footer sozlamalari, ijtimoiy linklar, umumiy sozlamalar.
- **Feedback Service**: bog‘lanish formasi/murojaatlar.
- **Media Service**: rasm/video fayllarni upload qilish.
- **Auth & Roles**: admin, editor, super admin rollari.

Monolit tarzda boshlab, keyinchalik servislar bo‘lib ajratish mumkin.

## 3. Kerakli maʼlumotlar modeli (DB entitylar)

### 3.1. News / Event (yangiliklar va tadbirlar)

Bir xil modeldan foydalanish mumkin (type = news | event).

**NewsEvent**
- id (PK)
- title
- slug
- summary (list uchun qisqa matn)
- content (HTML yoki rich text)
- type (news/event)
- coverImageId
- gallery (JSON)
- views
- publishedAt
- status (draft/published/archived)
- createdBy
- updatedAt

### 3.2. Rahbariyat

**Leadership**
- id
- fullName
- position
- phone
- email
- receptionDay (qabul vaqti)
- imageId
- order

### 3.3. Rais profili

**ChairmanProfile**
- id
- fullName
- position
- imageId
- socialLinks (JSON)
- isActive

### 3.4. Mahalla yettiligi

**MahallaRole**
- id
- title
- description (asosiy matn)
- tasks (JSON array yoki alohida jadval)
- iconId
- order

### 3.5. Mahalla haqida sahifasi

**PageContent** (sahifa kontentlari uchun umumiy model)
- id
- slug (mahalla-about, hujjatlar, bosh-sahifa-hero)
- title
- content (HTML/rich text)
- extra (JSON: meta, bo‘limlar, banner va hk)

### 3.6. Hujjatlar

**Document**
- id
- title
- number
- date
- city
- content (HTML/rich text)
- fileId (PDF, DOC)
- status
- publishedAt

### 3.7. Ommabop havolalar

**QuickLink**
- id
- title
- url
- iconId
- order

### 3.8. Sayt sozlamalari (header/footer)

**SiteSettings**
- id
- siteTitle
- address
- phone
- email
- agentName
- mapEmbedUrl
- socialLinks (JSON)

### 3.9. Murojaatlar

**Feedback**
- id
- phone
- message
- status (new/in-progress/resolved)
- createdAt

### 3.10. Media (rasmlar)

**Media**
- id
- url
- type (image/video/doc)
- altText
- createdAt

## 4. Asosiy logikalar

- **Yangilik/Tadbir roʻyxati**: pagination + filter (type, date).
- **Detail ko‘rishlar**: detail ochilganda views count oshirish.
- **SEO**: slug generatsiyasi, metadata.
- **Draft/Publish**: admin paneldan status boshqarish.
- **Media upload**: rasmlar, PDF hujjatlar.
- **Quick links**: dinamik roʻyxat.
- **Contact form**: yuborilgan murojaatni bazaga yozish, admin panelda ko‘rish.
- **Audit**: kim o‘zgartirganini log qilish.
- **Cache**: home sahifadagi listlar uchun Redis cache.

## 5. API endpointlar (namuna)

### Public API
- `GET /api/news?type=news&page=1&limit=10`
- `GET /api/news/:slug`
- `GET /api/events?page=1&limit=10` (news bilan birlashtirsa bo‘ladi)
- `GET /api/leadership`
- `GET /api/mahalla-roles`
- `GET /api/documents`
- `GET /api/page/mahalla-about`
- `GET /api/settings`
- `POST /api/feedback`

### Admin API
- `POST /api/admin/news`
- `PUT /api/admin/news/:id`
- `DELETE /api/admin/news/:id`
- `POST /api/admin/documents`
- `POST /api/admin/media`
- `PUT /api/admin/settings`

## 6. Frontend integratsiya

Frontend tarafda `axios` yoki `fetch` orqali yuqoridagi endpointlardan data olinadi. Hamma hardcoded arraylar o‘rniga:

- `useEffect` + API chaqiriqlari.
- `NewsCard`, `NewsAbout` detail sahifalari API data bilan ishlaydi.
- `Mahalla7`, `Rahbariyat`, `Rais` komponentlari backenddan kelgan maʼlumotlar bilan to‘ldiriladi.

## 7. Qo‘shimcha tavsiyalar

- Admin panel orqali kontentni boshqarish kerak.
- Role-based access: admin, editor, viewer.
- Fayllarni CDN orqali berish.
- Kelajakda ko‘p til (uz/ru/en) bo‘lishi mumkin — `contentTranslations` jadvali yoki `locale` maydoni bilan.

---

Shu arxitektura bilan sayt to‘liq dinamik bo‘ladi va kontentni kodga tegmasdan boshqarish imkoniyati yaratiladi.
