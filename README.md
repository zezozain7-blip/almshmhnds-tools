# أدوات الصور — المشمهندس (نسخة ONNX)

صفحة واحدة static (`index.html`) بتشغّل موديلات مفتوحة المصدر بالكامل داخل متصفح الزائر عبر ONNX Runtime Web.
لا يوجد build step، ولا رفع لأي صورة إلى أي سيرفر.

## الموديلات

| الأداة | الملف | الحجم | الترخيص | المصدر |
|---|---|---|---|---|
| إزالة الخلفية + الصور الشخصية | `models/isnet-int8.onnx` | 44 MB | MIT | https://huggingface.co/xrds/isnet-general-onnx-int8 |
| مسح العناصر | `models/migan.onnx` | 28 MB | Apache-2.0 | https://github.com/dvlab-research/MIGAN |
| تكبير وتحسين | `models/esrgan-x4v3.onnx` | 4.9 MB | BSD-3-Clause | https://github.com/xinntao/Real-ESRGAN |
| تلوين الصور | `models/colorizer.onnx` | 16 MB | Apache-2.0 | https://huggingface.co/User-2468/mini-unet-colorizer |

كل التراخيص تسمح بالاستخدام التجاري (الصفحة عليها إعلانات). استُبعدت موديلات بترخيص غير تجاري مثل RMBG‑1.4/2.0 من BRIA.

## كيف تعمل

- كل موديل يُحمَّل عند أول استخدام للأداة فقط (مش عند فتح الصفحة)، مع شريط تقدّم، ثم يُخزَّن في Cache Storage ويعمل من الذاكرة في الزيارات القادمة.
- ONNX Runtime Web 1.22 يُحمَّل من jsDelivr عند أول استخدام أداة. يستخدم WebGPU لو المتصفح بيدعمه، وإلا WASM.
- GitHub Pages لا يرسل ترويسات COOP/COEP، فـ WASM يعمل بـ thread واحد. WebGPU أسرع بكتير على الأجهزة اللي بتدعمه.

## الرفع

الملفات دي هي محتوى الريبو بالكامل: `index.html` + `models/` + `.nojekyll` + `README.md`.
أكبر ملف 44 ميجا (تحت حد GitHub 100 ميجا للملف)، ومجموع الموديلات 93 ميجا.
