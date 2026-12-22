# Front-End AI Playbook

Front-End + Yapay Zeka projelerinde (React, Next.js, Vite, TypeScript) AI kodlama ajanlarının güvenlik, streaming UX, tip güvenliği ve üretim kalitesi kurallarına uymasını sağlayan hazır **`AGENTS.md` (Rule)** ve **`SKILL.md` (Skill)** şablonlarını içerir.

## Rule (`AGENTS.md`) ve Skill (`SKILL.md`) Farkı

| Dosya | Ne Zaman Yüklenir? | Amacı |
| :--- | :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | **Her zaman aktif (Always-On)** | Asla ihlal edilmemesi gereken kırmızı çizgi kurallar (API anahtarı gizliliği, `XSS`, prompt injection, `AbortController`, `Zod` doğrulaması, `WCAG`). |
| [`.agents/skills/frontend-ai-engineering/SKILL.md`](./.agents/skills/frontend-ai-engineering/SKILL.md) | **İhtiyaç anında (On-Demand)** | AI özelliği geliştirirken veya incelerken adım adım uygulanacak mühendislik ve doğrulama iş akışı. |
| [`.agents/skills/frontend-ai-engineering/references/eval-checklist.md`](./.agents/skills/frontend-ai-engineering/references/eval-checklist.md) | **Referans (Progressive Disclosure)** | 12 senaryoluk başlangıç Eval tablosu, gözlemlenebilirlik metrikleri ve yayın öncesi denetim komutları. |

## Kendi Projene Nasıl Eklersin?

Mevcut herhangi bir React / Next.js / Vite projesinin kök dizinine şu dosya ve klasörü kopyalaman yeterlidir:

```text
senin-projen/
├── AGENTS.md
└── .agents/
    └── skills/
        └── frontend-ai-engineering/
            ├── SKILL.md
            └── references/
                └── eval-checklist.md
```

Kopyaladıktan sonra git'e ekleyip paylaştığında, ekibindeki tüm geliştiriciler ve uyumlu AI ajanları aynı kurallar ve kontrol listesiyle çalışır.

## Kapsanan Konular

### Temel Front-End + AI Pratikleri
- [x] Streaming (`SSE` / `ReadableStream`), `TTFT` ve `AbortController`
- [x] Structured Outputs (`Zod` / JSON Schema) ve Generative UI
- [x] Tool Calling / Function Calling ve kritik işlemlerde insan onayı
- [x] RAG ve tıklanabilir kaynak/alıntı gösterimi (citations)
- [x] Multimodal yükleme, doğrulama ve önizleme
- [x] Minimal, temiz UI Context tasarımı
- [x] Eksiksiz AI UX durumları ve `WCAG` erişilebilirliği

### Üretim Kalitesi İçin Kritik 6 Konu
- [x] **Güvenlik:** API proxy (BFF), `XSS`/Markdown sanitization ve prompt injection koruması
- [x] **Streaming UI Mühendisliği:** Yarım Markdown/JSON güvenliği, `React.memo` performansı ve akıllı auto-scroll
- [x] **Evals & Geri Bildirim:** 12 senaryoluk test seti, `👍 / 👎` ve telemetri metrikleri
- [x] **Maliyet & Model Seçimi:** Model routing, prompt/response caching, girdi ve rate limitleri
- [x] **Ekosistem Standartları:** Standart AI SDK kullanımı ve `MCP` (Model Context Protocol)
- [x] **On-Device AI Karar Kriteri:** `WebGPU` / `Transformers.js` uygunluk değerlendirmesi
