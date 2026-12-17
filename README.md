# نماذج مواقع عيادات ومستشفى

أربعة نماذج صفحات عربية (RTL) لعيادات ومستشفى، كل واحد في مجلد مستقل ومعه `index.html` في جذر المجلد. الصفحة الرئيسية في الجذر بتوصل للأربعة.

| المجلد | النموذج | الرابط |
| --- | --- | --- |
| `dental/` | عيادة أسنان | https://goeva1001-cpu.github.io/demos/dental/ |
| `cardio/` | عيادة قلب | https://goeva1001-cpu.github.io/demos/cardio/ |
| `cosmetic/` | عيادة جلدية وتجميل | https://goeva1001-cpu.github.io/demos/cosmetic/ |
| `hospital/` | مستشفى | https://goeva1001-cpu.github.io/demos/hospital/ |

## إيه الموجود في كل نموذج

هيرو يشرح العيادة ومين بتخدم، خدمات في كروت أو صفوف، بلوك «ليه إحنا»، فريق بالأدوار، زر حجز على واتساب، مواعيد العمل، العنوان والتليفون، وفوتر.

- HTML + CSS + SVG مكتوبين بالإيد، مفيش إطار عمل ولا خطوة بناء.
- مفيش أي خط خارجي (لا Google Fonts ولا مكتبات CDN) — الصفحة بتفتح من الملف نفسه.
- الصور محفوظة جوه المستودع، مش مربوطة من موقع تاني، ومقاسها مناسب للخانة وبتتحمل بـ `loading="lazy"` لما تكون تحت أول شاشة.

## البيانات أمثلة للعرض

أسماء العيادات، أرقام التليفون، العناوين، والمواعيد كلها أمثلة. أرقام واتساب أرقام وهمية بالصيغة الصحيحة (`+20 1xx 000 0000`) عشان تجربة زر الحجز تشتغل. قبل أي استخدام حقيقي لازم تتبدل ببيانات العيادة الحقيقية.

الفريق مكتوب بالأدوار بس (طبيب أسنان عام، أخصائي تقويم، …) بدون أسماء أو صور أشخاص، ومفيش أي شهادات أو سنوات خبرة مكتوبة كأنها حقيقية.

## مصادر الصور

كل الصور من [Pexels](https://www.pexels.com/license/) — رخصة Pexels بتسمح بالاستخدام المجاني التجاري وغير التجاري بدون إلزام بالإسناد. الصور محفوظة محليًا بعد قصها وتحويلها إلى WebP بجودة 72، والمقاس 1200×900.

| الملف | الصورة الأصلية | المصور |
| --- | --- | --- |
| `dental/img/hero.webp` | https://www.pexels.com/photo/blue-and-white-dental-chair-6809634/ | Pavel Danilyuk |
| `dental/img/chair.webp` | https://www.pexels.com/photo/interior-of-a-dentist-office-7422520/ | Emeric Kalil |
| `dental/img/tools.webp` | https://www.pexels.com/photo/medical-tools-placed-on-tray-in-modern-clinic-3884085/ | Andrea Piacquadio |
| `cardio/img/monitor.webp` | https://www.pexels.com/photo/ecg-monitor-in-hospital-5875565/ | Dalila Dalprat |
| `cardio/img/room.webp` | https://www.pexels.com/photo/medical-equipment-inside-a-room-4421501/ | Anna Shvets |
| `cardio/img/desk.webp` | https://www.pexels.com/photo/stethoscope-and-notebook-on-desk-5407238/ | Tima Miroshnichenko |
| `cosmetic/img/clinic-room.webp` | https://www.pexels.com/photo/new-treatment-room-16571739/ | Yusuf Çelik |
| `cosmetic/img/products.webp` | https://www.pexels.com/photo/elegant-flatlay-of-artisan-skincare-products-32565190/ | Daniel & Hannah Snipes |
| `cosmetic/img/treatment.webp` | https://www.pexels.com/photo/professional-facial-treatment-in-spa-setting-30809950/ | Mochammad Algi |
| `hospital/img/building.webp` | https://www.pexels.com/photo/modern-building-of-hospital-19447467/ | Mehmet Turgut Kirkgoz |
| `hospital/img/corridor.webp` | https://www.pexels.com/photo/empty-long-corridor-of-modern-hospital-4094199/ | Sandy Torchon |
| `hospital/img/equipment.webp` | https://www.pexels.com/photo/equipment-at-hospital-13697732/ | Jonathan Borba |

صور المرافق والأجهزة والديكور بس. مفيش صور أشخاص مستخدمة كأعضاء فريق، ومفيش صورة حد موضوعة تحت اسم طبيب.

## تشغيل محلي

افتح `index.html` في المتصفح، أو:

```bash
python3 -m http.server 8000
```

## النماذج الستة الجديدة

ستة نماذج لشركات ومصانع، كل واحد في مجلد مستقل، وكلهم متسجلين في الصفحة الرئيسية مع القطاع.

| المجلد | النموذج | الرابط |
| --- | --- | --- |
| `contractor/` | شركة مقاولات | https://goeva1001-cpu.github.io/demos/contractor/ |
| `food-trading/` | شركة تجارية وتوزيع منتجات غذائية | https://goeva1001-cpu.github.io/demos/food-trading/ |
| `accounting/` | مكتب محاسب قانوني | https://goeva1001-cpu.github.io/demos/accounting/ |
| `glass-factory/` | مصنع زجاج | https://goeva1001-cpu.github.io/demos/glass-factory/ |
| `plastic-factory/` | مصنع بلاستيك | https://goeva1001-cpu.github.io/demos/plastic-factory/ |
| `rebar-factory/` | مصنع حديد تسليح | https://goeva1001-cpu.github.io/demos/rebar-factory/ |

### مصادر صور النماذج الستة

كلها من Pexels، والترخيص بيسمح بالاستخدام التجاري المجاني. الصور محفوظة جوه المستودع، مش مربوطة من Pexels.

| الملف | المصدر | المصور |
| --- | --- | --- |
| `contractor/img/cranes.webp` | https://www.pexels.com/photo/13721959/ | Andreas Ebner |
| `contractor/img/interior.webp` | https://www.pexels.com/photo/12233662/ | YIMING TANG |
| `food-trading/img/boxes.webp` | https://www.pexels.com/photo/11678431/ | Mark Stebnicki |
| `food-trading/img/warehouse.webp` | https://www.pexels.com/photo/39351202/ | Galib Rahman Nadim |
| `accounting/img/workspace.webp` | https://www.pexels.com/photo/6694492/ | Tima Miroshnichenko |
| `accounting/img/desk.webp` | https://www.pexels.com/photo/33175669/ | Bia Limova |
| `glass-factory/img/line.webp` | https://www.pexels.com/photo/36423811/ | Keegan Checks |
| `glass-factory/img/bottles.webp` | https://www.pexels.com/photo/36423822/ | Keegan Checks |
| `plastic-factory/img/molds.webp` | https://www.pexels.com/photo/7221088/ | cottonbro studio |
| `plastic-factory/img/facility.webp` | https://www.pexels.com/photo/34221997/ | Freek Wolsink |
| `rebar-factory/img/grid.webp` | https://www.pexels.com/photo/39193533/ | NEOSiAM 18+ |
| `rebar-factory/img/site.webp` | https://www.pexels.com/photo/38520003/ | Vadym Alyekseyenko |
