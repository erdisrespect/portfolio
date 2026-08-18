# 🚀 راهنمای نصب و جایگزینی (CRITICAL!)

## ⚠️ **مهم جداً:**

فایل‌های قبلی‌ات **مشکل‌دار هستند!** باید **کاملاً** جایگزین شوند!

---

## 📋 **ساختار درست:**

```
my-portfolio/
│
├── src/
│   ├── pages/
│   │   ├── index.astro              ✅
│   │   ├── blog.astro               ✅
│   │   ├── projects.astro           ✅
│   │   ├── blog/
│   │   │   └── [id].astro           ✅
│   │   └── projects/
│   │       └── [id].astro           ✅
│   │
│   └── layouts/
│       └── Layout.astro             ✅ (در layouts، نه pages!)
│
├── public/
│   ├── profile-pic.jpg              ✅
│   └── music.mp3                    ✅
│
├── package.json                     ✅ (ROOT!)
├── astro.config.mjs                 ✅ (ROOT!)
├── .gitignore                       ✅ (ROOT!)
└── node_modules/                    (خودکار از npm)
```

---

## 🔧 **مراحل جایگزینی:**

### **مرحله 1: حذف فایل‌های غلط**

اگر `src/pages/` توی فایل‌های غلط هست:

```bash
# حذف فایل‌های غلط از pages
rm src/pages/package.json
rm src/pages/astro.config.mjs
rm src/pages/.gitignore
rm src/pages/Layout.astro  (اگر اینجا هست)
```

### **مرحله 2: ساختار صحیح بساز**

```bash
# اگه layouts نیست:
mkdir -p src/layouts

# اگه blog و projects پوشه‌ها نیستند:
mkdir -p src/pages/blog
mkdir -p src/pages/projects
```

### **مرحله 3: فایل‌های نیاز را کپی کن**

دانلود شده فایل‌ها:

**ROOT فایل‌ها (my-portfolio/):**
- ✅ `package.json`
- ✅ `astro.config.mjs`
- ✅ `.gitignore`

**src/layouts فایل‌ها:**
- ✅ `Layout.astro`

**src/pages فایل‌ها:**
- ✅ `index.astro`
- ✅ `blog.astro`
- ✅ `projects.astro`

**src/pages/blog فایل‌ها:**
- ✅ `[id].astro`

**src/pages/projects فایل‌ها:**
- ✅ `[id].astro`

### **مرحله 4: Public فایل‌ها اضافه کن**

```bash
mkdir -p public

# عکس و موسیقی اضافه کن:
# - public/profile-pic.jpg
# - public/music.mp3
```

### **مرحله 5: نصب Dependencies**

```bash
npm install
```

### **مرحله 6: تست**

```bash
npm run dev
# http://localhost:3000 باز شود ✅
```

### **مرحله 7: Git و Push**

```bash
# حذف cache
rm -rf node_modules/.vite

# اضافه کن
git add .

# Commit
git commit -m "Fix: Complete restructure - all files correct"

# Push
git push origin main
```

---

## 🎯 **وقتی Push کردی:**

Vercel **خودکار** re-deploy می‌کنه!

1. برو: https://vercel.com
2. پروژه‌ات رو ببین
3. منتظر بمان (2-3 دقیقه)
4. **✅ Build Successful** نشون داد؟

---

## ❌ **اگه هنوز خطا شد:**

اگه Vercel خطا داد:

```
Could not resolve "../layouts/Layout.astro"
```

یعنی `Layout.astro` موجود نیست!

✅ **حل:**
```bash
# بررسی کن:
ls src/layouts/

# اگه خالی است:
cat > src/layouts/Layout.astro << 'EOF'
---
const { title } = Astro.props;
---
<!DOCTYPE html>
<html>
<head>
  <title>{title}</title>
</head>
<body>
  <nav>
    <a href="/">← Back</a>
  </nav>
  <slot />
</body>
</html>
EOF
```

---

## 📝 **چک لیست نهایی:**

- [ ] تمام فایل‌های غلط از `src/pages/` حذف شدند
- [ ] `src/layouts/Layout.astro` موجود است
- [ ] `src/pages/blog/[id].astro` موجود است
- [ ] `src/pages/projects/[id].astro` موجود است
- [ ] `package.json`, `astro.config.mjs` در ROOT هستند
- [ ] `public/profile-pic.jpg` و `music.mp3` موجود‌اند
- [ ] `npm install` اجرا شد
- [ ] `npm run dev` کار کرد
- [ ] `git push` شد
- [ ] Vercel build موفق بود

---

**بعد از این مراحل، سایتت ✅ درست کار خواهد کرد!** 🚀
