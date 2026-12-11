# Hi, I'm Hariharan 👋

**Software Engineer | Full-Stack, Mobile, Cloud & Applied AI**

I build full-stack web and mobile products end to end, from requirements and architecture to CI/CD, monitoring and production support, and I add AI features where they help.

---

## What I work on

- **Full-stack web and mobile apps.** React, Next.js and React Native on the front end, with Python and Node.js behind them, shipped to web, iOS and Android.
- **Backends and APIs.** REST APIs with authentication and validation, built on Azure and AWS, with CI/CD and monitoring.
- **Product delivery from first idea to production.** Requirements, architecture, releases and support. I've been the first engineer on a team and owned the whole path.
- **AI features in real products.** LLM and vision-model features on Amazon Bedrock and Azure AI Foundry, tracked for latency, token use, cost and failures.

---

## Projects

### [5AM-OS](https://github.com/Hari0701/5AM-OS): an x86_64 kernel that explains itself

A teaching operating system in Rust (`#![no_std]`, one dependency). It narrates its own boot and reads live CPU state to explain what is under you: `explain gdt` walks the CPU's actual descriptor table and decodes the real bytes.

- **Swappable scheduler (5 policies) and page replacement (4 policies)**, changeable from the shell while the machine runs, then measurable with `bench sched` and `bench paging`.
- **Reproduces Bélády's anomaly** on real page tables, at the 1969 paper's own numbers.
- **108 self-tests that run inside the machine**, and **nine labs** that delete a working function and ask for it back.
- **A 15M-parameter Llama-2 transformer running in ring 0**, with no BLAS, no libm and no allocator on the inference path.

`Rust` · `no_std` · `x86_64` · paging · COW · demand paging · ELF · FAT16 · ring 3 · syscalls · SMP bring-up

### [react-native-v3-recaptcha](https://www.npmjs.com/package/react-native-v3-recaptcha)

Open-source npm library for invisible Google reCAPTCHA v3 in React Native, with a promise-based API, error handling and retries. 1,200+ downloads and used in real-world apps.

`TypeScript` · `React Native`

### [Sourced](https://sourced-silk.vercel.app): PDF table extraction

Two-stage extraction: geometric table detection first, then a vision model only to repair tables geometry cannot solve (borderless or scanned). A live demo compares it side by side with the pdfplumber baseline. `Python` · `FastAPI` · `Next.js`

### [vid-downloadr](https://github.com/Hari0701/vid-downloadr)

Self-hostable media downloader with a FastAPI backend, Next.js frontend and plugin-based sources via yt-dlp. No account needed, and files are deleted on a timer.

---

## Tech stack

**Languages:** TypeScript, JavaScript, Python, Rust
**AI:** Amazon Bedrock, Azure AI Foundry, Vision Language Models
**Frontend and mobile:** React, Next.js, Angular, React Native, Flutter, Tailwind CSS
**Backend:** Node.js, NestJS, Express, FastAPI
**Cloud and DevOps:** Azure, AWS, DigitalOcean, Firebase, Docker, GitHub Actions, Azure DevOps
**Data:** PostgreSQL, SQL Server, MongoDB, Cosmos DB, Redis

---

## Get in touch

[Portfolio](https://hariharanat.vercel.app) · [LinkedIn](https://www.linkedin.com/in/hari0701) · [Email](mailto:hari07.at@gmail.com)
