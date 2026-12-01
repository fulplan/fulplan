<div align="center">

# Mutasim Abubakar

### Full-Stack Product Engineer · Offensive Security & Red Team R&D

*I ship software that survives the real world — offline-first products for emerging markets, and the systems-level security tooling that proves how they break.*

[![GitHub](https://img.shields.io/badge/GitHub-fulplan-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/fulplan)
[![Medium](https://img.shields.io/badge/Medium-fulplan-000000?style=flat-square&logo=medium&logoColor=white)](https://fulplan.medium.com)
[![X](https://img.shields.io/badge/X-@fulplan-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/fulplan)

</div>

---

I'm a builder working across two disciplines most people keep separate: **shipping full-stack products** that hold up on cheap hardware and bad networks, and **offensive-security research** — building C2 frameworks, implants and tradecraft in authorized lab environments. The first teaches me how systems are supposed to work; the second teaches me how they actually fail. Each makes the other sharper.

Most of my work is in private repositories. This profile is a map of what I do.

---

## Product Engineering

**Multi-tenant SaaS, commerce and public-sector platforms — shipped, not slideware.**

🛒 **Antilt** — Multi-tenant retail **POS SaaS** for Ghana
Offline-first PWA that runs on cheap phones in direct sunlight. Per-tenant data isolation enforced at two layers, money stored as integer pesewas (never a float), event-sourced stock, and an offline queue that syncs sales when the network returns.
`React 19` · `TypeScript` · `Fastify` · `tRPC` · `Prisma` · `PostgreSQL` · `Redis` · `PWA`

🇺🇸 **ShopAmerica** — Full e-commerce storefront + headless backend
Next.js 16 storefront on a Medusa v2 backend owning products, carts, checkout, orders, fulfilment and CMS.
`Next.js 16` · `TypeScript` · `Medusa v2` · `PostgreSQL` · `Redis` · `Docker`

🏛️ **Nokware** — Public-sector operating system / ontology kernel
Turns public data into governed objects, typed actions and append-only audit — one read service backing the console, HTTP API and agent server so counts never drift between surfaces.
`Python` · `PostgreSQL` · `Docker` · event-sourced audit · ontology modelling

<sub>Also: Maney, Universewear, Salon POS and other commerce/SaaS builds.</sub>

---

## Offensive Security & Red Team R&D

**Authorized, lab-only research into adversary tradecraft — built from the metal up.**

I design and build offensive tooling to understand how real intrusions work: command-and-control frameworks, implants and the operational security around them. All of it runs on isolated lab infrastructure I own and control.

- **C2 frameworks** — multi-platform command-and-control: Rust and C implants, operator consoles, builder/stager pipelines, launcher lifecycle and OPSEC tooling
- **Implants & agents** — Windows (Rust/C), Android device-admin clients (Java), and C++ agents targeting established frameworks (Mythic)
- **Evasion & tradecraft** — malleable C2 profiles, persistence, recon tooling, detection-aware design
- **Reverse engineering & recon** — binary analysis, OSINT tooling, and runtime instrumentation

> Everything in this area is offensive-security *research* performed with authorization on hardware I own, isolated from production networks. Built to understand defense, not to enable harm.

---

## Tech

| | |
|---|---|
| **Languages** | TypeScript · JavaScript · Rust · C · C++ · Python · Java · Go |
| **Frontend** | React 19 · Next.js · Vite · Tailwind · PWA / offline-first |
| **Backend** | Node.js · Fastify · tRPC · Medusa · REST |
| **Data** | PostgreSQL (RLS, event sourcing) · Prisma · Redis · SQLite |
| **Security** | C2 design · implant dev · malleable profiles · reverse engineering · OPSEC |
| **Infra** | Docker · Railway · Render · Vercel · CI/CD · monorepos |

---

## How I build

- **Offline-first** — assume the network fails; design for it from line one
- **Real users, real constraints** — cheap phones, slow links, direct sunlight, one hand free
- **Money is sacred** — integers only, explicit currency, no silent precision loss
- **Security by design** — isolation enforced in depth, secrets never in the repo
- **Understand the attack to build the defense** — the two halves of the same craft

---

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=fulplan&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&theme=transparent)
![Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=fulplan&layout=compact&hide_border=true&count_private=true&langs_count=8&theme=transparent)

</div>

---

<div align="center">

**Open to opportunities** in full-stack product engineering and offensive security.

[![Email](https://img.shields.io/badge/Email-eserwaah57@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:eserwaah57@gmail.com) &nbsp; [![Medium](https://img.shields.io/badge/Writing-fulplan.medium.com-000000?style=flat-square&logo=medium&logoColor=white)](https://fulplan.medium.com)

</div>
