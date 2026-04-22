# 🥇 Gold Analyst AI — دليل الرفع على Vercel

## الملفات
```
gold-analyst/
├── api/
│   └── analyze.js      ← السيرفر (يخفي API Key)
├── public/
│   └── index.html      ← الواجهة
├── vercel.json         ← إعدادات Vercel
└── README.md
```

---

## خطوات الرفع (5 دقائق)

### 1️⃣ حمّل الملفات
- حمّل مجلد `gold-analyst` كاملاً على جهازك

### 2️⃣ أنشئ حساب Vercel
- اذهب إلى: https://vercel.com
- سجّل دخول بحساب GitHub أو Google (مجاني)

### 3️⃣ ارفع المشروع
- اضغط "Add New Project"
- اختر "Browse" وارفع المجلد
- أو استخدم GitHub: ارفع المجلد لـ repo جديد ثم اربطه بـ Vercel

### 4️⃣ أضف API Key (المهم!)
في Vercel Dashboard:
- اذهب لـ Settings → Environment Variables
- أضف:
  - Name: `ANTHROPIC_API_KEY`
  - Value: مفتاحك من https://console.anthropic.com
- اضغط Save

### 5️⃣ Deploy
- اضغط Deploy
- بعد دقيقة يعطيك رابط مثل: `https://gold-analyst-xxx.vercel.app`

---

## الحصول على API Key
1. اذهب إلى: https://console.anthropic.com
2. سجّل دخول
3. Settings → API Keys → Create Key
4. انسخ المفتاح (يبدأ بـ sk-ant-)

---

## ملاحظات
- المفتاح مخفي في السيرفر ✅
- الموقع مجاني على Vercel (حتى حد معين) ✅
- يعمل على الجوال والكمبيوتر ✅
