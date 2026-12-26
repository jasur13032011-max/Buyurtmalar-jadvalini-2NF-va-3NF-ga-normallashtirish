# Buyurtmalar-jadvalini-2NF-va-3NF-ga-normallashtirish
Quyida `buyurtma_qatorlari` jadvalini **1NF** holatidan **2NF** va **3NF** gacha bosqichma-bosqich normallashtirish SQL sxemasi va izohlari keltirilgan.

---

### 1. Boshlang'ich 1NF jadval va takrorlanish namunasi

Jadval allaqachon 1NF da (atomar qiymatlar, takrorlanuvchi ustun guruhlari yo'q), lekin `(buyurtma_id, mahsulot_nomi)` kompozit kalitiga qaramay, `mahsulot_narxi` va mijoz/shahar ma'lumotlari qatorlar bo'ylab ko'p marta takrorlanmoqda.

```sql
-- 1NF BOSHLANG'ICH JADVAL
-- Kompozit birlamchi kalit: (buyurtma_id, mahsulot_nomi)
CREATE TABLE buyurtma_qatorlari (
    buyurtma_id     INT NOT NULL,
    mahsulot_nomi VARCHAR(100) NOT NULL,
    miqdor          INT NOT NULL,
    mahsulot_narxi INT NOT NULL,
    mijoz_id        INT NOT NULL,
    mijoz_ism       VARCHAR(100) NOT NULL,
    mijoz_telefon   VARCHAR(30) NOT NULL,
    mijoz_shahri    VARCHAR(80) NOT NULL,
    shahar_viloyati VARCHAR(80) NOT NULL,
    PRIMARY KEY (buyurtma_id, mahsulot_nomi)
);

-- Takrorlanish (redundancy) ko'rinadigan namunaviy qatorlar
INSERT INTO buyurtma_qatorlari VALUES
(101, 'Noutbuk', 1, 8000000, 1, 'Aziza Karimova', '+998901112233', 'Toshkent', 'Toshkent viloyati'),
(101, 'Sichqoncha', 2, 150000, 1, 'Aziza Karimova', '+998901112233', 'Toshkent', 'Toshkent viloyati'),
(102, 'Sichqoncha', 1, 150000, 1, 'Aziza Karimova', '+998901112233', 'Toshkent', 'Toshkent viloyati'),
(103, 'Klaviatura', 1, 300000, 2, 'Bekzod Rustamov', '+998934445566', 'Samarqand', 'Samarqand viloyati');

```

---

### 2. Funksional bog'liqliklar tahlili (Qisman va Tranzitiv)

```sql
-- FUNKSIONAL BOG'LIQLIKLAR (FB):
--
-- [To'liq bog'liqlik - butun kalitga]
-- (buyurtma_id, mahsulot_nomi) -> miqdor
--   Izoh: Buyurtmadagi ma'lum mahsulot miqdori faqat ikkala kalit birga olinganda aniqlanadi.
--
-- [QISMAN BOG'LIQLIK - kalitning faqat bir qismiga]
-- mahsulot_nomi -> mahsulot_narxi   [QISMAN BOG'LIQLIK]
--   Izoh: mahsulot_narxi kompozit kalitning faqat 'mahsulot_nomi' qismiga bog'liq,
--   'buyurtma_id' ga bog'liq emas.
--
-- [TRANZITIV BOG'LIQLIKLAR - kalitdan tashqari ustunlar orqali]
-- (buyurtma_id, mahsulot_nomi) -> mijoz_id   [Kalitga bog'liq]
-- mijoz_id -> mijoz_ism, mijoz_telefon, mijoz_shahri   [TRANZITIV BOG'LIQLIK]
--   Izoh: Mijoz ma'lumotlari mijoz_id ga bog'liq; mijoz_id esa kalit (yoki buyurtma) orqali keladi.
--
-- mijoz_shahri -> shahar_viloyati   [TRANZITIV BOG'LIQLIK]
--   Izoh: shahar_viloyati kalitga ham emas, bevosita mijoz_id ga ham emas,
--   balki mijoz_shahri ustuniga bog'liq.

```

---

### 3. 2NF bosqichi: Qisman bog'liqlikni yo'qotish

**2NF** qoidasiga ko'ra, jadval 1NF da bo'lishi va har bir kalit bo'lmagan ustun **butun birlamchi kalitga** to'liq bog'liq bo'lishi kerak. `mahsulot_narxi` faqat `mahsulot_nomi` ga bog'liq bo'lgani uchun uni `mahsulotlar` jadvaliga ajratamiz.

```sql
-- 2NF BOSQICH: mahsulot_nomi -> mahsulot_narxi (qisman bog'liqlik) alohida jadvalga chiqarildi.
-- Eslatma: Bu bosqichda mijoz va shahar ustunlari hali 3NF ga ajratilmagan.

CREATE TABLE mahsulotlar_2nf (
    mahsulot_nomi VARCHAR(100) PRIMARY KEY,
    mahsulot_narxi INT NOT NULL
);

CREATE TABLE buyurtma_qatorlari_2nf (
    buyurtma_id     INT NOT NULL,
    mahsulot_nomi VARCHAR(100) NOT NULL,
    miqdor          INT NOT NULL,
    mijoz_id        INT NOT NULL,
    mijoz_ism       VARCHAR(100) NOT NULL,
    mijoz_telefon   VARCHAR(30) NOT NULL,
    mijoz_shahri    VARCHAR(80) NOT NULL,
    shahar_viloyati VARCHAR(80) NOT NULL,
    PRIMARY KEY (buyurtma_id, mahsulot_nomi),
    FOREIGN KEY (mahsulot_nomi) REFERENCES mahsulotlar_2nf(mahsulot_nomi)
);

```

---

### 4. 3NF bosqichi: Tranzitiv bog'liqliklarni yo'qotish va yakuniy 3NF sxema

**3NF** qoidasiga ko'ra, jadval 2NF da bo'lishi va hech bir kalit bo'lmagan ustun boshqa kalit bo'lmagan ustunga **tranzitiv** bog'liq bo'lmasligi kerak:

1. `shaharlar` jadvali ajratildi (`mijoz_shahri -> shahar_viloyati` tranzitiv bog'liqligini bartaraf etish uchun).
2. `mijozlar` jadvali ajratildi (`mijoz_id -> mijoz_ism, mijoz_telefon, mijoz_shahri` bog'liqligini markazlashtirish va `buyurtma_qatorlari` dagi takrorlanishni yo'qotish uchun).
3. `mahsulotlar` jadvali `mahsulot_nomi` asosida `FOREIGN KEY` bilan bog'landi.

```sql
-- ============================================================================
-- YAKUNIY 3NF SXEMA (PRIMARY KEY va FOREIGN KEY bog'lanishlari bilan)
-- ============================================================================

-- 1) Shaharlar jadvali: shahar nomi -> viloyat
CREATE TABLE shaharlar (
    shahar_nomi     VARCHAR(80) PRIMARY KEY,
    shahar_viloyati VARCHAR(80) NOT NULL
);

-- 2) Mijozlar jadvali: mijoz_id -> ism, telefon, shahar (FOREIGN KEY -> shaharlar)
CREATE TABLE mijozlar (
    mijoz_id      INT PRIMARY KEY,
    mijoz_ism     VARCHAR(100) NOT NULL,
    mijoz_telefon VARCHAR(30) NOT NULL,
    shahar_nomi   VARCHAR(80) NOT NULL,
    FOREIGN KEY (shahar_nomi) REFERENCES shaharlar(shahar_nomi)
);

-- 3) Mahsulotlar jadvali: mahsulot_nomi -> mahsulot_narxi
CREATE TABLE mahsulotlar (
    mahsulot_nomi VARCHAR(100) PRIMARY KEY,
    mahsulot_narxi INT NOT NULL
);

-- 4) Buyurtma qatorlari jadvali: (buyurtma_id, mahsulot_nomi) -> miqdor, mijoz_id
CREATE TABLE buyurtma_qatorlari (
    buyurtma_id     INT NOT NULL,
    mahsulot_nomi VARCHAR(100) NOT NULL,
    miqdor          INT NOT NULL,
    mijoz_id        INT NOT NULL,
    PRIMARY KEY (buyurtma_id, mahsulot_nomi),
    FOREIGN KEY (mahsulot_nomi) REFERENCES mahsulotlar(mahsulot_nomi),
    FOREIGN KEY (mijoz_id) REFERENCES mijozlar(mijoz_id)
);

-- Namuna ma'lumotlarni 3NF jadvallariga kiritish
INSERT INTO shaharlar VALUES
('Toshkent', 'Toshkent viloyati'),
('Samarqand', 'Samarqand viloyati');

INSERT INTO mijozlar VALUES
(1, 'Aziza Karimova', '+998901112233', 'Toshkent'),
(2, 'Bekzod Rustamov', '+998934445566', 'Samarqand');

INSERT INTO mahsulotlar VALUES
('Noutbuk', 8000000),
('Sichqoncha', 150000),
('Klaviatura', 300000);

INSERT INTO buyurtma_qatorlari VALUES
(101, 'Noutbuk', 1, 1),
(101, 'Sichqoncha', 2, 1),
(102, 'Sichqoncha', 1, 1),
(103, 'Klaviatura', 1, 2);

-- ============================================================================
-- YAKUNIY KOMMENT: HAR BIR BO'LINISH QAYSI ANOMALIYANI YO'QOTDI?
-- ============================================================================
-- 1. 2NF ga bo'lish (`mahsulotlar` jadvalini ajratish):
--    - Yangilanish (update) anomaliyasini yo'qotdi: mahsulot narxi o'zgarsa,
--      faqat `mahsulotlar` jadvalidagi bitta qator yangilanadi (barcha buyurtma
--      qatorlarini birma-bir o'zgartirish shart emas).
--    - Qo'shish (insert) anomaliyasini qisman kamaytirdi: yangi mahsulot narxini
--      hali buyurtma tushmasdan turib ham saqlash mumkin.
--    - O'chirish (delete) anomaliyasini qisman kamaytirdi: oxirgi buyurtma
--      o'chirilsa ham mahsulotning narx ma'lumoti yo'qolmaydi.
--
-- 2. 3NF ga bo'lish (`mijozlar` va `shaharlar` jadvallarini ajratish):
--    - Mijoz ma'lumotlari (`mijozlar`) ajratilgach, mijoz telefonini yoki ismini
--      o'zgartirishda bir nechta buyurtma qatorini tahrirlash (update anomaliyasi)
--      va oxirgi buyurtma o'chirilganda mijoz haqidagi ma'lumot yo'qolishi
--      (delete anomaliyasi) bartaraf etildi.
--    - Shahar va viloyat (`shaharlar`) alohida jadvalga chiqarilgach, bir shahardagi
--      mijozlar ko'payganda viloyat nomining takrorlanishi va viloyat nomi
--      o'zgarganda yuzaga keladigan yangilanish anomaliyasi to'liq yo'qotildi;
--      shuningdek, hali mijoz bo'lmagan shahar-viloyat juftligini ham oldindan
--      kiritish (insert anomaliyasi yo'qolishi) mumkin bo'ldi.

```
https://share.gemini.google/egJLcXN13VF
1NF, 2NF va 3NF normallashtirish bo'yicha 4 savollik test tayyorlandi. Unda atomar ustunlar, qisman funksional bog'liqliklar va tranzitiv bog'liqliklarni aniqlash ko'rib chiqiladi. Qiyinlik darajasi yoki mavzu yo'nalishini istalgan vaqt o'zgartirishingiz mumkin.
