# 01 — Business process (As-Is / To-Be)

redirect-manager คือสมุดจดกฎ redirect (path, ปลายทาง, สถานะ 301/302/307) พร้อมตัวทดสอบ path แบบตรงตัว และปุ่มสร้าง short path `/s/<code>` เก็บใน `localStorage` ของ browser ผู้ใช้คือผู้เยี่ยมชม portfolio หรือผู้ร่างกฎก่อนเขียน config จริง ไม่มีอะไรนำกฎที่ผู้ใช้สร้างหรือ short path ไปใช้กับคำขอจริง (มีเพียง `/more-projects` ที่ redirect ไป `https://bookchaowalit.com/` ตาม `next.config.ts`)

Last reviewed: 2026-11-28 · commit `b420dfd`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens the site"] --> RD{"read localStorage redirect-manager-v1"}
  RD -->|"missing or corrupt"| ST["2 starter rules"]
  RD -->|"read blocked"| MEMO["2 starter rules, edits kept in memory only"] --> ACT
  RD -->|"valid"| STACK["saved rule stack"]
  ST --> ACT["add, check path, generate short path, remove"]
  STACK --> ACT
  ACT -->|"add: no leading slash, from equals to, duplicate from (Add button is disabled while From or To is empty)"| REF["error shown, stack unchanged"]
  ACT -->|"add ok"| SAVE["write rules to localStorage"]
  SAVE -->|"write throws, e.g. storage full"| KEEP["change shown this page only, lost on reload"]
  ACT -->|"Generate short path"| GEN["free /s/ + 6 chars, up to 20 draws, fills FROM field only"]
  ACT -->|"check path, exact match"| CHK["matching rule or No route found"]
  ACT -->|"remove: saved at once"| SAVE
  SAVE -.->|"after remove"| UNDO["Undo toast closes after 6 s; Undo writes the rules back"]
  AG["Caller POST /api/mcp"] --> MCP["JSON-RPC: get_starter_rules, test_path on starter rules or rules sent by caller"]
  MCP -->|"invalid rules -32602, unknown tool or method"| ERR["JSON-RPC error"]
  ERRS["Browser or server error"] --> SEN["Sentry, errors only, only when NEXT_PUBLIC_SENTRY_DSN is set"]
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> OWN["Vercel Git link builds every push to main, production updates when the build succeeds (verified 2026-11-28; not gated by CI)"] --> LIVE["Live site: production = main HEAD 9ffdd20"]
```

Sources: `lib/redirects.ts`, `lib/local-store.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: ไม่มีส่วนใดเขียน config redirect จริง (ไม่มี server, CDN หรือ `_redirects`); เมื่อสุ่ม short path ชนกันครบ 20 ครั้ง `generateShortPath` คืน null และ UI แสดง `Could not find a free short path; try again.` โดยไม่เปลี่ยนช่อง From; MCP ไม่มี tool สร้าง short path

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> VG["Vercel Git deploy on push to main"] --> LIVE["Live site"]
```

ส่วนกระบวนการของแอป (หน้าเว็บและ `/api/mcp`): ไม่มี To-Be ที่เขียนไว้

Sources: `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel deploy ด้วย CLI เท่านั้น (Git link ชี้ repo เก่า) ทำให้ push ไป main ไม่ deploy และ live ช้ากว่า main → Vercel Git deploy ทุกครั้งที่ push ไป main | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-redirect-manager-frontend` Git link → `bookchaowalit-website/marketing-redirect-manager-web`, production branch `main` |
| G2 | แอปลิงก์สั้นแยก repo (redirect-manager และ link-analytics; url-shortener รวมเข้ามาแล้ว) → owner ตัดสินว่ารวมเป็นแอป short-links เดียวหรือไม่ | decide | owner | `PRODUCT.md` §Boundaries; `marketing-link-analytics-web/PRODUCT.md` §Consolidation note |
| G3 | ไม่มี To-Be ของกระบวนการแอป (เช่น เขียน redirect จริง) → owner กำหนดหรือยืนยันว่าคงเป็นสมุดจด | decide | owner | `PRODUCT.md` §What does not work |

## Open questions

- Known limits ใน `PRODUCT.md` (สองแท็บเขียนพร้อมกัน, error self-redirect ค้าง, `NEXT_PUBLIC_SITE_URL` ที่มี path) เป็นข้อบกพร่องที่ยังไม่แก้ ไม่ใช่ To-Be
- ไม่มีคำถามค้างเรื่อง deploy: production = main HEAD 9ffdd20 ผ่าน Vercel Git (ตรวจกับ Vercel API 2026-11-28)
