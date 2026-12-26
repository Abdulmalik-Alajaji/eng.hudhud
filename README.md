# Hudhud Engineering · هدهد الهندسة

An offline wayfinding web app that guides engineering students to any classroom, professor's office or facility inside the college. No GPS, no app-store install.

**[Live site](https://abdulmalik-alajaji.github.io/eng.hudhud/)** · [العربية](#بالعربية) · [English](#english)

> **Status:** the full experience works end to end on demo data (a banner says so on the site). Entering the real building data is the next phase.

---

## English

### The problem
GPS is unreliable indoors, and new students lose time looking for halls and offices spread across buildings and floors.

### How it works
1. **Set where you are, without GPS:** pick the nearest room or facility (most accurate), tap your spot on the floor map, or choose a landmark from a list.
2. **Type a room code or a professor's name.**
3. **Get the shortest route** in meters (with the approximate number of steps), drawn on the floor map with written directions. When the floor changes, it points to the nearest stairs or elevator, then **Next** shows the new floor.

### Features
- **Works offline** after the first visit (PWA), and can be added to the home screen on Android and iPhone.
- **Shortest-path routing** (Dijkstra) over corridors, passages between buildings, stairs and elevators, with an **elevator-only** option for anyone who cannot use stairs.
- **Shareable routes:** the route is kept in the URL, so it can be sent to a friend and the back button works.
- **Admin page** to edit the map data in the browser and export it as JSON. No server and no login keys.
- **Arabic, mobile-first interface** with a dark theme and an optional beige light theme.
- **Animated hoopoe identity** on a custom animation engine (no external library), with the lightning flash kept under 3 flashes per second for people with photosensitivity.
- **Fully static and private:** no backend and no requests to outside sites while students use it, enforced by a Content-Security-Policy.

### Tech stack
TypeScript · Vite · Vitest + jsdom · Service Worker · SVG maps · GitHub Actions → GitHub Pages. No runtime dependencies.

### Quality checks
`npm run verify` runs a secret scan, a type check, 200+ unit tests, the production build, and a build check (total site size capped at 5 MB, offline file list complete). GitHub Actions runs it on every pull request before merging.

### Project structure
| Path | Contents |
|---|---|
| `src/route/` | campus graph, shortest path, written directions |
| `src/admin/` | in-browser data editor |
| `src/pwa/` | service worker and home-screen install card |
| `src/hudhud/` | hoopoe identity and animation engine |
| `data/` | floors, places and professors (JSON) |
| `scripts/` | build, size and secret checks |

| Page | Purpose |
|---|---|
| `index.html` | the student app |
| `admin.html` | data editor for the team |
| `preview.html` | identity and animation preview |
| `debug.html` | routing test page for development |

### Run locally
Requires Node.js 22 or later.

```bash
npm ci
npm run dev      # local dev server
npm run verify   # all checks
```

### Credits
Font: IBM Plex Sans Arabic, SIL Open Font License 1.1 (`src/assets/fonts/OFL-LICENSE.txt`).

---

## بالعربية

### المشكلة
الـ GPS لا يعمل بدقة داخل المباني، والطلاب الجدد يضيّعون وقتهم في البحث عن القاعات والمكاتب الموزعة على مبانٍ وأدوار مختلفة.

### طريقة العمل
1. **حدّد مكانك بدون GPS:** اختر أقرب قاعة أو مرفق حولك (الأدق)، أو انقر على مكانك في خريطة الدور، أو اختر معلمًا من قائمة جاهزة.
2. **اكتب رمز القاعة أو اسم الدكتور.**
3. **احصل على أقصر طريق** بالأمتار (مع عدد الخطوات التقريبي)، مرسومًا على خريطة الدور مع شرح مكتوب. وإذا اختلف الدور يدلّك على أقرب درج أو مصعد، ثم يعرض زر **التالي** خريطة الدور الجديد.

### المزايا
- **يعمل بدون نت** بعد أول فتح (PWA)، ويمكن إضافته إلى الشاشة الرئيسية في أندرويد والآيفون.
- **حساب أقصر طريق** (خوارزمية Dijkstra) عبر الممرات والممرات بين المباني والدرج والمصاعد، مع خيار **المصعد فقط** لمن لا يستطيع الدرج.
- **مشاركة الطريق:** الطريق محفوظ في الرابط، فيمكن إرساله لصديق ويعمل زر الرجوع.
- **صفحة إدارة** لتعديل بيانات الخرائط من المتصفح وتنزيلها بصيغة JSON، بلا خادم ولا مفاتيح دخول.
- **واجهة عربية مصممة للجوال أولًا،** بمظهر داكن ومظهر فاتح بيج اختياري.
- **هوية الهدهد المتحركة** بمحرك حركة خاص بالمشروع (بلا مكتبات خارجية)، مع حد أقصى 3 ومضات في الثانية حفاظًا على من لديهم حساسية للضوء.
- **ثابت بالكامل ويحترم الخصوصية:** لا خادم ولا طلبات لأي موقع خارجي أثناء استخدام الطلاب، وتفرض ذلك سياسة Content-Security-Policy.

### التقنيات
TypeScript · Vite · Vitest وjsdom · Service Worker · خرائط SVG · النشر عبر GitHub Actions إلى GitHub Pages. بلا مكتبات تشغيل خارجية.

### فحوص الجودة
الأمر `npm run verify` يشغّل فحص الأسرار، وفحص الأنواع، وأكثر من 200 اختبار، وبناء النسخة النهائية، وفحص البناء (حجم الموقع كاملًا لا يتجاوز 5 ميجابايت، واكتمال ملفات العمل بدون نت). ويشغّله GitHub Actions على كل طلب دمج قبل قبوله.

### التشغيل محليًا
يحتاج Node.js 22 أو أحدث.

```bash
npm ci
npm run dev      # خادم تطوير محلي
npm run verify   # كل الفحوص
```

### الحقوق
الخط: IBM Plex Sans Arabic، برخصة SIL Open Font License 1.1.
