# MobSF-Security-Guide
Beginner-friendly guide to MobSF for mobile application static analysis and security testing.

# MobSF nima?

**MobSF (Mobile Security Framework)** — mobil ilovalarni xavfsizlik bo‘yicha avtomatik tahlil qilishga yordam beradigan platforma.

Oddiy qilib:

**APK / IPA → MobSF → Avtomatik tahlil → Security Report**

MobSF Android va iOS ilovalarini tekshirishda ishlatiladi.

---

# MobSF nima uchun kerak?

MobSF yordamida mobil ilovaning xavfsizligi tezda tekshiriladi.

Masalan, u:

* ilova qanday permissionlardan foydalanishini;
* xavfli konfiguratsiyalarni;
* hardcoded password, API key yoki tokenlarni;
* WebView sozlamalarini;
* HTTP ishlatilishini;
* zaif kriptografiyani;
* exported komponentlarni;
* ilovaning sertifikat ma'lumotlarini

tekshirishga yordam beradi.

---

# MobSF qanday ishlaydi?

MobSF'ga APK yoki IPA fayl yuklanadi.

Masalan:

```text
application.apk
↓
MobSF
↓
Static Analysis
↓
Zaifliklar va xavfsizlik ma'lumotlari
↓
Report
```

MobSF ko‘p tekshiruvlarni avtomatik bajaradi.

---

# Static Analysis

**Static Analysis** — ilovani ishga tushirmasdan uning ichki fayllari va kodlarini tekshirish.

Masalan:

```text
APK
↓
AndroidManifest.xml
↓
Source Code
↓
Resources
↓
Security tekshiruvlari
```

MobSF bularni avtomatik tahlil qilib beradi.

---

# MobSF ichida nimalarni ko‘rish mumkin?

## 1. Application Information

Bu bo‘limda ilova haqida umumiy ma'lumotlar ko‘rsatiladi.

Masalan:

* App Name
* Package Name
* Version
* Minimum SDK
* Target SDK
* File Size
* Hash qiymatlari

---

## 2. AndroidManifest.xml

MobSF ilovaning `AndroidManifest.xml` faylini tahlil qiladi.

Bu yerda:

* Permissions
* Activities
* Services
* Receivers
* Providers
* Exported Components

kabi ma'lumotlarni ko‘rish mumkin.

---

## 3. Source Code Analysis

MobSF ilova kodlarini tahlil qilib, xavfsizlik bilan bog‘liq shubhali joylarni aniqlashga yordam beradi.

Masalan:

```text
password
token
api_key
secret
WebView
HTTP
```

kabi ma'lumotlar aniqlanishi mumkin.

---

## 4. Security Analysis

MobSF topilgan xavfsizlik muammolarini alohida ko‘rsatadi.

Ularning xavf darajasi ham ko‘rsatilishi mumkin.

Masalan:

```text
High
Medium
Warning
Info
```

Bu qaysi muammoga birinchi e'tibor berish kerakligini tushunishga yordam beradi.

---

# MobSF orqali qanday zaifliklarni topish mumkin?

## 1. Hardcoded Password

Kod ichida parol yozib qo‘yilgan bo‘lishi mumkin.

Masalan:

```java
String password = "admin123";
```

Bu xavfli, chunki APK'ni tahlil qilgan odam parolni ko‘rishi mumkin.

### Nima qilish kerak?

Parolni ilova kodida ochiq saqlamaslik kerak.

---

## 2. Hardcoded API Key yoki Token

Masalan:

```java
String apiKey = "ABC123456";
```

yoki:

```java
String token = "XYZ987";
```

Bu API Key yoki Token ilova ichiga yozib qo‘yilganini bildirishi mumkin.

### Nima qilish kerak?

Kalitning maxfiyligi va qanday huquqlarga ega ekanini tekshirish kerak. Maxfiy kalitlarni APK ichida saqlamaslik kerak.

---

## 3. WebView muammolari

MobSF WebView bilan bog‘liq xavfli sozlamalarni aniqlashga yordam beradi.

Masalan:

```java
webView.getSettings().setJavaScriptEnabled(true);
```

Bu o‘zi zaiflik emas, ammo noto‘g‘ri ishlatilsa xavf tug‘dirishi mumkin.

### Nima qilish kerak?

WebView qaysi URL'larni ochishi va tashqi ma'lumotlar qanday tekshirilishini ko‘rib chiqish kerak.

---

## 4. Log ichida maxfiy ma'lumot

Masalan:

```java
Log.d("TOKEN", token);
```

bo‘lsa, token logga yozilishi mumkin.

### Nima qilish kerak?

Quyidagi maxfiy ma'lumotlarni logga yozmaslik kerak:

```text
Password
Token
API Key
Secret
Shaxsiy ma'lumotlar
```

---

# MobSF va JADX-GUI farqi

## JADX-GUI

JADX-GUI'da APK'ni ochib, kodlarni asosan **qo‘lda tahlil qilamiz**.

```text
APK
↓
JADX-GUI
↓
Source Code
↓
Qo‘lda tahlil
```

## MobSF

MobSF ko‘p xavfsizlik tekshiruvlarini **avtomatik bajaradi**.

```text
APK
↓
MobSF
↓
Avtomatik Security Analysis
↓
Report
```

Shuning uchun:

**MobSF = avtomatik tahlil**

**JADX-GUI = qo‘lda chuqurroq tahlil**

Ularni birga ishlatish mumkin:

```text
MobSF
↓
Shubhali joyni topish
↓
JADX-GUI
↓
Kodini batafsil tekshirish
```

---

# Topilgan zaiflik bilan nima qilamiz?

Zaiflik topilgandan keyin avval uning haqiqiy xavfsizlik muammosi ekanini tekshirish kerak.

Jarayon:

```text
Zaiflik topildi
↓
Tekshiriladi
↓
Xavf darajasi aniqlanadi
↓
Dalil yozib olinadi
↓
Hisobot tayyorlanadi
↓
Tuzatish tavsiya qilinadi
```
