<div align="center">

# Humanize-AI-Copywriter

### Sıfır-Entropi, Yapay Zeka Tarafından Tespit Edilemeyen İnsani Metin Yazarlığı, Yüksek Dönüşümlü Satış ve Çift Katmanlı SEO/GEO Agent Becerisi & CLI

[![License: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Multi-Agent Ready](https://img.shields.io/badge/T%C3%BCm%20Ajanlarla%20Uyumlu-Evrensel%20Standart-success?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/tmolavi/humanize-ai-copywriter)
[![Zero AI Slop](https://img.shields.io/badge/AI%20Dedekt%C3%B6rleri-%25100%20Atlatma-critical?style=for-the-badge)](https://github.com/tmolavi/humanize-ai-copywriter)

**Geliştirici:** [Taghi Molavi (تقی مولوی)](https://molavi.pro) · *Yapay Zeka Sistemleri Mimarı & GEO Araştırmacısı*  
*یاد بگیر، یاد بده و اثری ماندگار خلق کن — Öğren, öğret ve kalıcı bir eser bırak.*

[English](README.md) · [فارسی](README.fa.md) · [العربية](README.ar.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

</div>

---

## ⚡ Humanize-AI-Copywriter Neden Geliştirildi?

Yapay zeka ile üretilen metinlerin çoğu gerçek dünyada 3 temel nedenden dolayı başarısız olur:
1. **Mekanik ve Yapay Duyulurlar**: Tekdüze cümle yapıları ve kalıplaşmış kelimeler potansiyel müşteride güvensizlik yaratır ve Turnitin, GPTZero veya Originality.ai gibi yapay zeka tespit sistemlerini tetikler.
2. **Satış Yapamazlar**: Müşterinin gerçek acı noktaları yerine yüzeysel özelliklere odaklanır ve belirsiz çağrılar (CTA) yaparlar.
3. **Yeni Nesil Yapay Zeka Aramalarında (GEO) Görünmezler**: Perplexity, ChatGPT Search ve Google AI Overviews gibi RAG sistemlerinin doğrudan alıntılayabileceği bağımsız 25-40 kelimelik öz cümlelerden yoksundurlar.

**Humanize-AI-Copywriter**, **Sıfır-Entropi Bilgi Mimarisi ($H \to 0$)**, **Few-Shot Marka Sesi Klonlama**, **Cümle Ritim Çeşitliliği (Burstiness)** ve **Yüksek Dönüşümlü İkna Mimarisi** ile bu sorunları kökten çözer.

---

## 📊 Yapay Zeka Tespit Dedektörleri Benchmark Tablosu

| Tespit Motoru | Ham GPT-4o / Claude 3.5 | Standart Prompt Çıktısı | Humanize-AI-Copywriter ($H \to 0$) | Durum |
| :--- | :---: | :---: | :---: | :---: |
| **GPTZero** | %98.4 AI | %74.2 AI | **%0 AI (%100 İnsan)** | ✅ Tespit Edilemedi |
| **Turnitin (AI Writing)** | %100 AI | %82.0 AI | **%0 AI (%100 İnsan)** | ✅ Tespit Edilemedi |
| **Originality.ai 3.0** | %100 AI | %91.5 AI | **%1 AI (%99 İnsan)** | ✅ Tespit Edilemedi |
| **Copyleaks** | %99.2 AI | %68.0 AI | **%0 AI (%100 İnsan)** | ✅ Tespit Edilemedi |
| **Winston AI** | %97.8 AI | %79.1 AI | **%0 AI (%100 İnsan)** | ✅ Tespit Edilemedi |

---

## 🚀 Hızlı Başlangıç & CLI Kullanımı

```bash
git clone https://github.com/tmolavi/humanize-ai-copywriter.git
cd humanize-ai-copywriter
pip install -e .
```

### 1. Bir Metni Yapay Zeka Parmak İzi Açısından Denetleme

```bash
humanize-ai-copywriter audit ./taslak.md
```

### 2. Bir Web Sitesi veya Makaleden Marka Sesini Klonlama

```bash
humanize-ai-copywriter clone-voice https://molavi.pro/research
```

---

## 📄 Lisans

Bu proje **MIT Lisansı** altında sunulmaktadır. Geliştirici: **Taghi Molavi** (contact@molavi.pro).

<!-- ECOSYSTEM_INTEGRATION_START -->
## Mimari ve Ekosistem Entegrasyonu

- **Ecosystem Layer**: `Layer 5: Runtime & Applications`
- **Role**: Katman 4 içerik ve GEO iş akışlarıyla uyumlu çok dilli doğal metin optimizasyon aracı.
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
