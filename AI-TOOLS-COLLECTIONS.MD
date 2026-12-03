# AI Tools & Resources

## 1. AI Agent & Orchestration
- [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) — Spec-driven development dengan independent AI review.
- [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) — Multi-agent orchestration dan task delegation.
- [Plannotator](https://github.com/backnotprop/plannotator) — Visual plan review, annotation, dan human approval.
- [AG-UI](https://github.com/ag-ui-protocol/ag-ui) — Protocol komunikasi antara AI agent dan frontend.
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) — Mengelola Markdown dan knowledge base.

## 2. Software Engineering & Code Intelligence
- [Superpowers](https://github.com/obra/superpowers) — Brainstorming, planning, TDD, debugging, dan code review.
- [CodeGraph](https://github.com/colbymchenry/codegraph) — Codebase intelligence, dependency, dan symbol mapping.
- [Kiri](https://github.com/libracoder/kiri) — Lightweight Docker-compatible container runtime.

## 3. Security & Quality Assurance
- [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) — Security audit dan vulnerability detection.
- [Claude BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — Bug bounty dan application security testing.

## 4. UI/UX & Frontend Development
- [SmoothUI](https://github.com/educlopez/smoothui) — Animated React UI components.
- [Amicro](https://github.com/Subhan-code/Amicro--Micro-transitions-) — React micro-interactions dan animations.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) — Website visual design quality.
- [Web Design Guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) — UI/UX, accessibility, dan frontend guidelines.
- [Awesome Design MD](https://github.com/voltagent/awesome-design-md) — Kumpulan DESIGN.md sebagai referensi desain.
- [Impeccable](https://github.com/pbakaus/impeccable) — UI design critique dan visual refinement.
- [Emil Kowalski Skills](https://github.com/emilkowalski/skills) — Animation dan interaction design.
- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance-src) — Modern web development dan browser best practices.

## 5. Research, Knowledge & RAG
- [Firecrawl](https://github.com/firecrawl/firecrawl) — Web crawling, scraping, dan content extraction.
- [RAG-Anything](https://github.com/HKUDS/RAG-Anything) — Multimodal RAG untuk document processing.
- [Multilingual E5 Small](https://huggingface.co/intfloat/multilingual-e5-small) — Multilingual embedding untuk semantic search dan RAG.

## 6. Automation & Infrastructure
- [Playwright](https://github.com/microsoft/playwright) — Browser automation dan end-to-end testing.
- [RAEA](https://github.com/shinyobjectz/raea) — AI-assisted rendering untuk video, motion graphics, dan 3D.
- [Diagram Design](https://github.com/cathrynlavery/diagram-design) — Architecture diagrams dan technical diagrams.

## 7. Business, Trading & Productivity
- [Founder Skill](https://github.com/Jakeschincariol/founder-skill) — Business research dan product planning.
- [Claude Trading Skills](https://github.com/tradermonty/claude-trading-skills) — Trading analysis, risk management, dan journaling.
- [I Have ADHD](https://github.com/ayghri/i-have-adhd) — Productivity dan action-oriented response guidelines.

---

# Prioritas Implementasi

Prioritas berdasarkan dampak terhadap kemampuan Hermes, frekuensi penggunaan, dan manfaat lintas profile.

| Prioritas | Tools | Alasan |
|---|---|---|
| P0 — Wajib | Superpowers | Meningkatkan kualitas proses coding, debugging, dan problem solving. |
| P0 — Wajib | Firecrawl | Memberikan kemampuan riset web dan pengumpulan informasi terstruktur. |
| P0 — Wajib | Playwright | Memungkinkan agent melakukan browser automation dan testing nyata. |
| P0 — Wajib | Cloudflare Security Audit | Menambahkan lapisan pemeriksaan keamanan sebelum perubahan diterapkan. |
| P1 — Tinggi | CodeGraph | Membantu agent memahami struktur dan dependency codebase sebelum mengubah kode. |
| P1 — Tinggi | Plannotator | Memungkinkan review rencana sebelum agent menjalankan pekerjaan berisiko. |
| P1 — Tinggi | Obsidian Skills | Menjadi fondasi knowledge base yang dapat digunakan lintas profile. |
| P1 — Tinggi | Web Design Guidelines | Meningkatkan kualitas UI, accessibility, dan konsistensi frontend. |
| P1 — Tinggi | RAG-Anything + E5 | Membangun knowledge retrieval dari dokumentasi dan berbagai jenis dokumen. |
| P2 — Menengah | Elephant-Goldfish Model | Memperkuat proses validasi spesifikasi dan independent review. |
| P2 — Menengah | Claude BugHunter | Memperluas kemampuan security testing. |
| P2 — Menengah | Diagram Design | Membantu dokumentasi arsitektur dan visualisasi sistem. |
| P2 — Menengah | Impeccable + Taste Skill | Meningkatkan kualitas visual dan evaluasi UI. |
| P2 — Menengah | AG-UI | Berguna jika nantinya Hermes memiliki dashboard atau frontend interaktif. |
| P2 — Menengah | Founder Skill | Berguna untuk riset dan pengembangan ide produk. |
| P2 — Menengah | Trading Skills | Berguna untuk analisis trading, risk management, dan journaling. |
| P2 — Menengah | Emil Kowalski Skills | Referensi motion dan interaction design. |
| P2 — Menengah | Modern Web Guidance | Referensi pengembangan web modern. |
| P2 — Menengah | Awesome Design MD | Referensi desain dan design system. |
| P2 — Menengah | SmoothUI + Amicro | Komponen dan animasi frontend. |
| P2 — Menengah | I Have ADHD | Panduan produktivitas dan penyusunan tindakan. |
| P3 — Rendah | Oh My OpenAgent | Berpotensi tumpang tindih dengan orchestration bawaan Hermes. Evaluasi sebelum digunakan. |
| P3 — Rendah | Kiri | Tidak menjadi kebutuhan utama jika infrastruktur container sudah berjalan baik. |
| P3 — Rendah | RAEA | Relevan jika mulai membangun pipeline video atau motion graphics. |

# Arsitektur Integrasi yang Direkomendasikan

Gunakan pendekatan **Central Orchestrator + Specialist Profiles + Shared Knowledge**.

Jangan memasang semua tools ke semua profile. Setiap profile hanya mendapatkan skill dan akses yang sesuai tanggung jawabnya.

## 1. Pembagian Integrasi Profile

| Hermes Profile | Tools / Integrasi | Tanggung Jawab |
|---|---|---|
| Manager | Plannotator, Obsidian Skills | Menerima request, membuat rencana, membagi tugas, memantau progres, dan meminta approval. |
| Research | Firecrawl, RAG-Anything, E5, Obsidian Skills | Riset web, mengumpulkan dokumentasi, mengolah informasi, dan menyimpan knowledge. |
| Backend | Superpowers, CodeGraph, Playwright, Elephant-Goldfish | Analisis codebase, implementasi backend, debugging, TDD, dan code review. |
| DevOps | Playwright, Cloudflare Security Audit, Diagram Design | Infrastruktur, CI/CD, deployment, security audit, dan dokumentasi arsitektur. |
| QA / Security* | Playwright, Cloudflare Security Audit, Claude BugHunter | Testing, vulnerability assessment, dan validasi hasil pekerjaan. |
| Frontend / UI* | Superpowers, Web Design Guidelines, Impeccable, Taste Skill, SmoothUI, Amicro, Emil Kowalski Skills, Modern Web Guidance | Implementasi frontend, UI/UX, accessibility, dan visual refinement. |
| Business / Product* | Founder Skill | Riset pasar, validasi ide, dan product planning. |
| Trading* | Claude Trading Skills | Analisis trading, risk management, dan trading journal. |

*Profile bertanda (*) hanya digunakan jika memang tersedia dalam inventory Hermes. Jangan membuat profile baru sebelum memeriksa 12/13 profile yang sudah ada.*

## 2. Alur Kerja Antar-Profile

```text
                  USER / TELEGRAM
                         |
                         v
                  MANAGER PROFILE
                  (Orchestrator)
                         |
                  Create Task / Plan
                         |
                         v
                   KANBAN BUS
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       RESEARCH       BACKEND         DEVOPS
          |              |              |
          v              v              v
       FIRECRAWL      SUPERPOWERS    SECURITY AUDIT
       RAG / E5       CODEGRAPH      PLAYWRIGHT
          |              |              |
          +--------------+--------------+
                         |
                         v
                   QA / REVIEW
                         |
                         v
                  MANAGER APPROVAL
                         |
                         v
                   RESULT TO USER
```

Gunakan Kanban sebagai sumber status dan task utama. Gunakan `message_agent` untuk komunikasi langsung antar-profile, bukan sebagai pengganti Kanban.

## 3. Aturan Integrasi

1. **Manager sebagai single entry point:** Semua request dari Telegram masuk ke Manager.
2. **Specialist execution:** Manager mendelegasikan tugas berdasarkan spesialisasi profile.
3. **Shared Knowledge:** Dokumentasi, hasil riset, dan keputusan penting disimpan dalam knowledge base yang dapat diakses sesuai permission.
4. **Human approval:** Perubahan production, penghapusan data, perubahan infrastruktur kritis, dan tindakan berisiko wajib mendapat persetujuan.
5. **Independent review:** Tugas coding dan security harus memiliki tahap validasi terpisah dari agent yang mengerjakannya.
6. **Least privilege:** Setiap profile hanya mendapatkan tool, credential, dan permission yang diperlukan.

## 4. Urutan Implementasi

1. Pasang Superpowers pada Backend.
2. Integrasikan Firecrawl pada Research.
3. Integrasikan Playwright untuk Backend dan QA.
4. Integrasikan Cloudflare Security Audit pada DevOps atau QA/Security.
5. Tambahkan CodeGraph untuk analisis codebase.
6. Bangun shared knowledge menggunakan Obsidian Skills + RAG + E5.
7. Tambahkan Plannotator untuk review rencana dan approval.
8. Integrasikan tools P2 sesuai kebutuhan pekerjaan nyata.

**Prinsip utama:** Hermes tetap menjadi orchestration engine. Tools di atas berfungsi sebagai kemampuan tambahan untuk specialist, bukan menggantikan mekanisme delegation, Kanban, atau komunikasi antar-profile yang sudah ada.

Total: 27 resources dalam 7 kategori.
