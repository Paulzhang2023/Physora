[English](https://github.com/Paulzhang2023/Physora/blob/main/.github/README.md) | [简体中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-CN.md) | [繁體中文](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.zh-TW.md) | [日本語](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ja.md) | [한국어](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.ko.md) | [Español](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.es.md) | [Português](https://github.com/Paulzhang2023/Physora/blob/main/docs/README.pt-BR.md) | **العربية**

<div dir="rtl">

# Physora

**محرك ثلاثي الأبعاد بدون واجهة (Headless) ومستقل عن محرك التصيير للحركة والكينماتيكا والتلامس المرن بلغة TypeScript.**

[خارطة الطريق Roadmap](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md) · [سجل التطوير Development Log](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md)

**[جميع التجارب](https://paulzhang2023.github.io/Physora/?lang=ar)** · [النقل بذراعين](https://paulzhang2023.github.io/Physora/?dual) · [التحقق من الخطط](https://paulzhang2023.github.io/Physora/?plan)

جرّب المحاكاة في المتصفح. يضم المستودع الوثائق وسجلات التحقق. الشفرة وحزم npm قيد الإعداد.

| [اليد التكيفية](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [المشي](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ar) | [الرفع المشترك](https://paulzhang2023.github.io/Physora/?scene=team&lang=ar) |
| --- | --- | --- |
| [![اليد التكيفية](https://paulzhang2023.github.io/Physora/demo-natural.jpg)](https://paulzhang2023.github.io/Physora/adaptive-hand-lab/) | [![المشي](https://paulzhang2023.github.io/Physora/demo-walk.jpg)](https://paulzhang2023.github.io/Physora/?scene=walk&cadence=105&rate=1&lang=ar) | [![الرفع المشترك](https://paulzhang2023.github.io/Physora/demo-team.jpg)](https://paulzhang2023.github.io/Physora/?scene=team&lang=ar) |
| غيّر الجسم وراقب الأصابع. | غيّر وتيرة المشي وراقب الخطوات. | حرّك مركز الكتلة وقارن الأحمال. |

---

## ما هو Physora؟

Physora هو محرك خفيف ومستقل عن محرك التصيير لـ **التحكم في الحركة ثلاثية الأبعاد، والكينماتيكا، ومحاكاة التلامس المرن** بلغة TypeScript.

يتيح للمطورين تشغيل الأذرع الروبوتية والهياكل البشرية والآليات الصناعية والأسطح القابلة للتشوه عبر بنية حتمية بدون واجهة—سواء للتحقق الدفعي في **Node.js** أو للتكامل الفوري مع **Three.js / WebGPU** وغيرها من محركات التصيير.

* **استقلالية تامة عن محرك التصيير**: لا تعتمد الوحدات الأساسية للحركة والهياكل والأسطح على واجهات المتصفح أو أي محرك رسوميات.
* **مصمم لتطبيقات الهندسة الفعلية**: مناسب لروبوتات الويب والتحكم عن بُعد، والتحقق الخفيف للذكاء الاصطناعي المتجسد (Embodied AI)، والتوائم الرقمية الصناعية، ومحاكاة التلامس المرن التفاعلية.

---

## البنية الأساسية

| الوحدة | نظرة عامة |
| :--- | :--- |
| **`@physora/motion`** | مسارات منحنية فضائية سلسة، تحكم تلقائي بالسرعة في المنعطفات، تنسيق مسارات الوضعية، مزامنة متعددة المحاور، تتبع مغلق للمسار، تجنب العقبات، وتحكم بالقوة |
| **`@physora/rig`** | هياكل عامة بدون تبعيات للأنظمة الشجرية والمغلقة، كينماتيكا عكسية (IK) متعددة الدرجات، أولويات المهام، حدود المفاصل، ومنع التصادم المستمر |
| **`@physora/human`** | نماذج هيكل بشري مستقلة (جسم كامل / مبسط)، أبعاد بارامترية للجسم والأطراف، وتنسيق الوصول بكامل الجسم |
| **`@physora/surface`** | استعلامات تلامس للشبكات الديناميكية بدون تبعيات، منع الاختراق، السحب المماسي، مواد مرنة متعددة الطبقات، وتغذية راجعة لقوى التلامس |
| **`@physora/core` & Adapters** | حلقة محاكاة بخطوة زمنية ثابتة، تكامل مع فيزياء الأجسام الصلبة، ومحولات تصيير (مثل Three.js وإعادة توجيه GLB) |

---

## التحقق المحلي

الأولوية للتحكم الدقيق والتغذية الراجعة عند التلامس. النتائج من محاكاة برمجية دون معايرة على أجهزة فعلية.

**SDK 0.31.0 · 311/311 ✓**

* **أداء الحل عالي التردد** (Apple M5 Pro · Node.js 24.24.0 · محاكاة برمجية):
  * وسيط **0.38 ms** لكل خطوة عند 120 Hz لـ 20 سلسلة ذراع عند الامتداد الكامل؛
  * وسيط **0.61 ms** لكل خطوة عند 120 Hz لحل قيود جسم بشري كامل من 81 عقدة؛
  * **تتبع الوضعية المغلق** (60 / 120 / 240 Hz): خطأ تتبع موضع ذروي **< 0.5 mm** على الأذرع الروبوتية والوصول البشري بثبات القدمين (1.55 m / 1.85 m)، مع انحراف للقدمين ضمن حدود دقة الفاصلة العائمة (~10⁻¹⁵ m).

راجع [DEVELOPMENT.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/DEVELOPMENT.ar.md) لسجل الإصدارات والقياسات التفصيلية، و[ROADMAP.md](https://github.com/Paulzhang2023/Physora/blob/main/docs/ROADMAP.ar.md) للمراحل القادمة.

> ملاحظة: ينشر هذا المستودع حالياً نظرة عامة على المشروع وخارطة الطريق وسجلات التحقق المحلية. يجري التحضير للإصدار العام للشيفرة المصدرية وحزم npm. جميع القياسات ناتجة عن محاكاة برمجية.

---

## الترخيص والاستخدام التجاري

يعتمد Physora نموذج ترخيص ثنائي المستوى ملائماً للفرق الصغيرة (سيتم نشر نص `LICENSE` الرسمي مع إصدار الشيفرة المصدرية):

* **الاستخدام المجاني (Free Tier)**: مجاني للأفراد والبحث الأكاديمي و**الفرق الصغيرة المكونة من 10 أشخاص أو أقل (≤ 10 أشخاص)**.
* **الترخيص التجاري (Commercial License)**: مطلوب لـ **الفرق أو المؤسسات التي تضم أكثر من 10 أشخاص (> 10 أشخاص)** للاستخدام الإنتاجي أو الدمج في المنتجات التجارية أو النشر الداخلي واسع النطاق.

للحصول على ترخيص تجاري أو حلول مخصصة أو دعم مؤسسي، يرجى التواصل مباشرة مع المؤلف عبر GitHub: **[@Paulzhang2023](https://github.com/Paulzhang2023)** (أو فتح Issue في هذا المستودع).

</div>
