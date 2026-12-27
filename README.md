# AI_JsonViewer

<div align="center">

**أرشيفك الشخصي لمحادثات الذكاء الاصطناعي — يعمل بالكامل في متصفحك**

<img width="2560" height="1600" alt="Screenshot 1" src="https://github.com/user-attachments/assets/5afdd849-d0a2-4f4a-a747-f760b109e155" />

</div>

---

## ✨ المميزات

### 📥 استيراد ذكي
- كشف تلقائي للمنصة (ChatGPT، Claude، ChatGLM، Qwen، Mistral، صيغ عامة)
- معاينة الاستيراد مع عدد المحادثات والعناوين
- إمكانية تغيير المنصة يدوياً
- دعم استيراد ملفات متعددة

<img width="2560" height="1600" alt="Screenshot 2" src="https://github.com/user-attachments/assets/63180cc6-09d5-49f0-b6b2-f985ac4bad84" />

### 🗂️ التنظيم
- هيكل مجلدات متداخلة
- وسوم ملونة للمحادثات
- تثبيت المحادثات المهمة
- بحث نصي كامل في جميع المحتويات

<img width="2560" height="1600" alt="Screenshot 3" src="https://github.com/user-attachments/assets/dada9919-ac17-47f1-b672-3e7279aa82cc" />

### 💬 أدوات المحادثة
- واجهة فقاعات دردشة جميلة
- تحرير وإضافة وحذف الرسائل
- تلوين الرسائل بشكل فردي
- ردود فعل بالإيموجي
- تقييم بالنجوم (1–5)
- ملاحظات لاصقة لكل محادثة
- طي الرسائل الطويلة تلقائياً

<img width="2560" height="1600" alt="Screenshot 4" src="https://github.com/user-attachments/assets/c688f372-3a58-4813-b632-47349e00ce06" />

<img width="2560" height="1600" alt="Screenshot 5" src="https://github.com/user-attachments/assets/062fe6b3-aa62-40c6-abd9-1b6ddbec04be" />

### 📤 خيارات التصدير
- Markdown
- Joplin
- JSON
- نص عادي
- CSV (Excel)
- PDF (عبر الطباعة)
- مشاركة كنص أو كملف

### 📊 التحليلات
- خريطة نشاط بأسلوب GitHub
- رسم بياني لنشاط آخر 30 يوم
- توزيع الرسائل (مستخدم vs مساعد)
- خريطة حرارية للنشاط حسب الساعة
- إحصائيات المحادثات

<img width="2560" height="1600" alt="Screenshot 6" src="https://github.com/user-attachments/assets/c0a4154d-74a0-4f92-8f62-0168c4fa27dc" />

<img width="2560" height="1600" alt="Screenshot 7" src="https://github.com/user-attachments/assets/641404af-c335-4d4d-90af-a181b27836ac" />

### 🔐 الخصوصية والأمان
- جميع البيانات محفوظة محلياً (LocalStorage)
- قفل التطبيق بكلمة مرور
- قفل محادثات محددة بشكل منفصل
- لا خوادم خارجية ولا تتبع

### 🎨 التخصيص
- 10 ثيمات جاهزة (داكن، فاتح، AMOLED، سيبيا، Nord، Dracula، Solarized، Gruvbox، Tokyo Night، Pixel)
- محرر ثيمات مع منتقي ألوان
- دعم CSS مخصص
- خطوط عربية وإنجليزية (Cairo، Amiri، Inter، JetBrains Mono، وغيرها)
- تحكم في حجم الخط والتباعد
- خلفيات مخصصة

<img width="2560" height="1600" alt="Screenshot 8" src="https://github.com/user-attachments/assets/9ba8e8ad-d6dd-4cef-a630-a6464b1b6d71" />

<img width="2560" height="1600" alt="Screenshot 9" src="https://github.com/user-attachments/assets/c95b1d38-21d8-4c63-9426-896267de71d5" />

### ⚡ الإنتاجية
- مؤقت بومودورو مدمج
- وضع التركيز للقراءة بدون مشتتات
- Quick Switcher (Ctrl+K)
- دعم التراجع/الإعادة
- سلة محذوفات مع استرجاع
- كشف المحادثات المكررة
- مكتبة الأوامر
- اختصارات لوحة مفاتيح
- دعم اللغتين العربية والإنجليزية (RTL/LTR)

<img width="2560" height="1600" alt="Screenshot 10" src="https://github.com/user-attachments/assets/6befac7d-dace-4e03-92b5-864a6e06637f" />

<img width="2560" height="1600" alt="Screenshot 11" src="https://github.com/user-attachments/assets/6be23a02-7bac-4cfc-9791-a819cac473cc" />

<img width="2560" height="1600" alt="Screenshot 12" src="https://github.com/user-attachments/assets/4cf6558e-8f6c-44a2-85a4-6f5b2b049c83" />

---

## 🚀 البدء

### الخيار 1: فتح مباشر
افتح ملف `index.html` في أي متصفح حديث.

### الخيار 2: تشغيل محلي (موصى به)
```bash
# باستخدام Python
python -m http.server 8000

# باستخدام Node.js
npx serve .

# باستخدام PHP
php -S localhost:8000
```

ثم افتح `http://localhost:8000` في متصفحك.

---

## 📁 هيكل المشروع

```
├── index.html          # الملف الرئيسي
├── css/
│   ├── base.css        # المتغيرات والإعدادات
│   ├── layout.css      # تخطيط التطبيق والشريط الجانبي
│   ├── components.css  # مكونات الواجهة
│   ├── responsive.css  # استعلامات الوسائط والجوال
│   └── pixel.css       # ثيم Pixel الرجعي
└── js/
    ├── main.js         # نقطة الدخول والتوجيه
    ├── state.js        # إدارة الحالة والحفظ
    ├── conversations.js # عمليات المحادثات
    ├── folders.js      # إدارة المجلدات
    ├── markdown.js     # عارض Markdown
    ├── helpers.js      # دوال مساعدة
    ├── icons.js        # نظام الأيقونات
    ├── adapters/       # محولات المنصات
    │   ├── index.js    # سجل المحولات
    │   ├── chatgpt.js  # صيغة ChatGPT
    │   ├── claude.js   # صيغة Claude
    │   ├── chatglm.js  # صيغة ChatGLM
    │   ├── qwen.js     # صيغة Qwen
    │   ├── mistral.js  # صيغة Mistral
    │   ├── deepseek.js # DeepSeek (قيد التطوير)
    │   ├── general.js  # الصيغة العامة
    │   └── utils.js    # أدوات المحولات المشتركة
    ├── features/       # الوحدات الإضافية
    │   ├── analytics.js
    │   ├── charts.js
    │   ├── pomodoro.js
    │   ├── security.js
    │   └── theme-editor.js
    ├── ui/             # مكونات الواجهة
    │   ├── modals.js
    │   ├── pickers.js
    │   └── sidebar.js
    └── views/          # عروض الصفحات
        ├── chat.js
        ├── folder.js
        ├── home.js
        └── tasks.js
```

---

## ⌨️ اختصارات لوحة المفاتيح

| الاختصار | الوظيفة |
|---|---|
| `Ctrl+K` | Quick Switcher |
| `Ctrl+F` | البحث |
| `Ctrl+H` | الرئيسية |
| `Ctrl+Z` | تراجع |
| `Ctrl+Y` | إعادة |
| `Ctrl+Shift+T` | مهمة جديدة |
| `Ctrl+B` | تبديل الشريط الجانبي |
| `Esc` | إغلاق النافذة |

---

## 🌐 المنصات المدعومة

| المنصة | الحالة |
|---|---|
| ChatGPT | ✅ مدعوم |
| Claude | ✅ مدعوم |
| ChatGLM | ✅ مدعوم |
| Qwen | ✅ مدعوم |
| Mistral | ✅ مدعوم |
| DeepSeek | 🚧 قيد التطوير |
| JSON عام | ✅ مدعوم |

---

## 🔒 إشعار الخصوصية

- **جميع البيانات محفوظة محلياً** في LocalStorage بالمتصفح
- لا يتم إرسال أي بيانات لأي خادم خارجي
- قفل التطبيق يمنع الوصول العرضي فقط من خلال الواجهة
- البيانات محفوظة كنص صريح ويمكن الوصول إليها عبر أدوات المطور بالمتصفح
- للبيانات الحساسة، فكر في استخدام ملفات تعريف المتصفح أو أدوات التشفير

---

## 🛠️ التقنيات المستخدمة

- **HTML/CSS/JavaScript خالص** — بدون أطر عمل
- **ES Modules** للبنية المعيارية
- **Canvas API** للرسوم البيانية
- **Web Crypto API** لتشفير كلمة المرور
- **Web Speech API** لإدخال الصوت
- **LocalStorage** لحفظ البيانات

---

## 📝 الترخيص

هذا المشروع مفتوح المصدر ومتاح للاستخدام الشخصي.

---

## 🤝 المساهمة

المساهمات مرحب بها! المجالات التي تحتاج للمساعدة:
- تنفيذ محول DeepSeek
- محولات منصات إضافية
- تحسينات الواجهة وتجربة المستخدم
- إصلاح الأخطاء والتحسينات

---

<div align="center">

**صُنع بـ ❤️ للمجتمع العربي**

📄 **[README in English](https://github.com/FatehRamya/AI_JsonViewer/blob/9224108423dd2be6a6d7e282dca1f0957ff9f556/readmeEN.md)**

</div>
