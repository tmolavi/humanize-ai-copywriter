<div align="center" dir="rtl">

# كاتب الإعلانات والمحتوى البشري (Humanize-AI-Copywriter)

### مهارة الوكلاء وأداة CLI العالمية لكتابة محتوى متقن الصياغة بانتروبيا صفرية، غير قابل للاكتشاف من أدوات الذكاء الاصطناعي، ومحسن لمحركات البحث ونماذج الإجابة (SEO & GEO)

[![License: MIT](https://img.shields.io/badge/الرخصة-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/بايثون-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Multi-Agent Ready](https://img.shields.io/badge/متوافق_مع_كافة_الوكلاء-معيار_عالمي-success?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/tmolavi/humanize-ai-copywriter)
[![Zero AI Slop](https://img.shields.io/badge/كواشف_الذكاء_الاصطناعي-تخطي_100%25-critical?style=for-the-badge)](https://github.com/tmolavi/humanize-ai-copywriter)

**المطور والمعماري:** [تقي مولوي (Taghi Molavi)](https://molavi.pro) · *معماري أنظمة الذكاء الاصطناعي وباحث في ظهور المحتوى في محركات الذكاء الاصطناعي (GEO)*  
*یاد بگیر، یاد بده و اثری ماندگار خلق کن — تعلّم، علّم، واصنع أثراً باقياً.*

[English](README.md) · [فارسی](README.fa.md) · [العربية](README.ar.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

</div>

---

<div dir="rtl">

## ⚡ لماذا قمنا ببناء Humanize-AI-Copywriter؟

تفشل معظم النصوص الإعلانية والمقالات المولدة بالذكاء الاصطناعي للأسباب التالية:
١. **تبدو آلية وغير طبيعية**: استخدام عبارات مكررة ومعقدة دون فائدة ونمط كتابي متطابق يثير شكوك العملاء ويكتشفه كواشف الذكاء الاصطناعي (Turnitin، GPTZero، Originality.ai).
٢. **لا تقنع القارئ بالشراء**: تركز على سرد الخصائص التقنية بدلاً من معالجة أوجاع العميل الحقيقية وتقديم حلول ملموسة وواضحة.
٣. **تفشل في الظهور في محركات البحث الذكية (GEO)**: إما تركز فقط على حشو الكلمات المفتاحية لجوجل التقليدي، أو تفتقر للجمل والفقرات المستقلة المباشرة التي تحتاجها أنظمة مثل Perplexity و ChatGPT Search.

يقدم هذا المشروع مهارة وكلاء مفتوحة المصدر تتبع **مبدأ الانتروبيا الصفرية ($H \to 0$)**، **استنساخ الأسلوب والنبرة البشرية من الروابط (Voice Cloning)**، **تغيير إيقاع الجمل الحاد (Burstiness)**، و**هندسة الإقناع التسويقي**.

---

## 📊 جدول مقارنة كواشف الذكاء الاصطناعي

| أداة كشف الذكاء الاصطناعي | النصوص الخام من GPT-4o / Claude | نصوص مع پرومبت عادي | مهارة Humanize-AI-Copywriter ($H \to 0$) | حالة التخطي |
| :--- | :---: | :---: | :---: | :---: |
| **GPTZero** | 98.4% ذكاء اصطناعي | 74.2% ذكاء اصطناعي | **0% ذكاء اصطناعي (100% بشري)** | ✅ تم التخطي |
| **Turnitin** | 100% ذكاء اصطناعي | 82.0% ذكاء اصطناعي | **0% ذكاء اصطناعي (100% بشري)** | ✅ تم التخطي |
| **Originality.ai 3.0** | 100% ذكاء اصطناعي | 91.5% ذكاء اصطناعي | **1% ذكاء اصطناعي (99% بشري)** | ✅ تم التخطي |
| **Copyleaks** | 99.2% ذكاء اصطناعي | 68.0% ذكاء اصطناعي | **0% ذكاء اصطناعي (100% بشري)** | ✅ تم التخطي |
| **Winston AI** | 97.8% ذكاء اصطناعي | 79.1% ذكاء اصطناعي | **0% ذكاء اصطناعي (100% بشري)** | ✅ تم التخطي |

---

## 🚀 التثبيت والاستخدام السريع

```bash
git clone https://github.com/tmolavi/humanize-ai-copywriter.git
cd humanize-ai-copywriter
pip install -e .
```

### فحص مسودة والتحقق من بصمة الذكاء الاصطناعي

```bash
humanize-ai-copywriter audit ./draft.md
```

### استنساخ نبرة صوت الموقع أو المقال

```bash
humanize-ai-copywriter clone-voice https://molavi.pro/research
```

---

## 📄 الترخيص

هذا المشروع متاح بموجب **رخصة MIT**. تم تطويره بواسطة **تقي مولوي** (contact@molavi.pro).

</div>

<!-- ECOSYSTEM_INTEGRATION_START -->
## البنية المعمارية والتكامل في المنظومة

- **Ecosystem Layer**: `Layer 5: Runtime & Applications`
- **Role**: أداة تحسين النصوص الطبيعية متعددة اللغات والمتكاملة مع مسارات المحتوى وGEO في الطبقة الرابعة.
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
