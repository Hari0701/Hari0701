# Hi, I'm Hariharan 👋

**Software Engineer | Applied AI, Full-Stack, Mobile & Cloud**
Senior Platform Engineer at [Infiligence Technologies](https://www.infiligence.com/) · Chennai, India

I build document-intelligence systems and ship full-stack web and mobile products end to end, from requirements and architecture to CI/CD, monitoring and production support.

---

## What I work on

- **Document intelligence:** custom extraction pipelines that use Vision Language Models on Amazon Bedrock, with field-level provenance so every extracted value traces back to its page and text location. AI is used only where deterministic parsing falls short, which keeps cost down and works across any document layout.
- **Applied AI:** Amazon Bedrock and Microsoft Azure AI Foundry, with observability on latency, token usage, cost and failures.
- **Full-stack and mobile:** React, Next.js, Node.js, NestJS, FastAPI, React Native and Flutter, shipped to web, iOS and Android.
- **Cloud:** Azure, AWS and DigitalOcean, with CI/CD on Azure DevOps and GitHub Actions.

---

## Projects

### [5AM-OS](https://github.com/Hari0701/5AM-OS): an x86_64 kernel that explains itself

A teaching operating system in Rust (`#![no_std]`, one dependency). It narrates its own boot and reads live CPU state to explain what is under you: `explain gdt` walks the CPU's actual descriptor table and decodes the real bytes.

- **Swappable scheduler (5 policies) and page replacement (4 policies)**, changeable from the shell while the machine runs, then measurable with `bench sched` and `bench paging`.
- **Reproduces Bélády's anomaly** on real page tables, at the 1969 paper's own numbers.
- **108 self-tests that run inside the machine**, and **nine labs** that delete a working function and ask for it back.
- **A 15M-parameter Llama-2 transformer running in ring 0**, with no BLAS, no libm and no allocator on the inference path.

`Rust` · `no_std` · `x86_64` · paging · COW · demand paging · ELF · FAT16 · ring 3 · syscalls · SMP bring-up

### [GlasshouseDB](https://github.com/Hari0701/glasshousedb): a database that shows its work

A multi-language database engine (Rust storage, Go SQL layer, Python cost estimator). Every query returns a trace of exactly how it was answered, and every write is versioned so you can query any earlier state.

- **ACID transactions**, proven with a real crash-recovery test: SIGKILL at random points mid-transaction, 25/25 trials recovered entirely present or entirely absent.
- **An in-process (cgo/FFI) storage path** that closes the gap an internal gRPC hop was creating — up to **18.5x faster**, and it now beats both SQLite and PostgreSQL on point lookups.
- **Multi-database support and triggers**, versioned time-travel queries (`AS OF VERSION`), and a Next.js dashboard — all shipped in one Docker image.

`Rust` · `Go` · `Python` · `Next.js` · `Docker` · gRPC · cgo/FFI · ACID · WAL

### [react-native-v3-recaptcha](https://www.npmjs.com/package/react-native-v3-recaptcha)

Open-source npm library for invisible Google reCAPTCHA v3 in React Native, with a promise-based API, error handling and retries. 1,200+ downloads and used in real-world apps.

### [doclens](https://doclens-demo.web.app): PDF extraction engine that keeps exact layout

A from-scratch Rust core with its own PDF parser, content interpreter, fonts and table analysis. The demo's inspector draws what it read on top of the page; try the samples or upload your own. `Rust` · PDF internals · `Docker` · Cloud Run

### [vid-downloadr](https://github.com/Hari0701/vid-downloadr)

Self-hostable media downloader with a FastAPI backend, Next.js frontend and plugin-based sources via yt-dlp. No account needed, and files are deleted on a timer.

---

## Open source

I publish updated versions of libraries that are no longer maintained.

- **React 19 replacements:** [react-sticky-19](https://www.npmjs.com/package/react-sticky-19), [react-transition-group-19](https://www.npmjs.com/package/react-transition-group-19), [react-input-mask-19](https://www.npmjs.com/package/react-input-mask-19), [react-sizeme-19](https://www.npmjs.com/package/react-sizeme-19), [react-dotdotdot-19](https://www.npmjs.com/package/react-dotdotdot-19), [react-click-outside-19](https://www.npmjs.com/package/react-click-outside-19)
- **Newer Python fixes:** [boto-maintained](https://pypi.org/project/boto-maintained/) (boto 2 on Python 3.12–3.14), [fs-maintained](https://pypi.org/project/fs-maintained/), [aioredis-maintained](https://pypi.org/project/aioredis-maintained/), [ratelimiter-maintained](https://pypi.org/project/ratelimiter-maintained/)
- **Node fixes:** [spdy-h2](https://www.npmjs.com/package/spdy-h2) (replaces the spdy server, which fails on Node 24 and later)
- **Also:** [nprogress-ts](https://www.npmjs.com/package/nprogress-ts), [react-native-parsed-text-next](https://www.npmjs.com/package/react-native-parsed-text-next), [react-native-confetti-cannon-ts](https://www.npmjs.com/package/react-native-confetti-cannon-ts)

---

## Tech stack

**Languages:** TypeScript, JavaScript, Python, Rust
**AI:** Amazon Bedrock, Azure AI Foundry, Vision Language Models, OCR, document extraction
**Frontend and mobile:** React, Next.js, Angular, React Native, Flutter, Tailwind CSS
**Backend:** Node.js, NestJS, Express, FastAPI
**Cloud and DevOps:** Azure, AWS, DigitalOcean, Firebase, Docker, GitHub Actions, Azure DevOps
**Data:** PostgreSQL, SQL Server, MongoDB, Cosmos DB, Redis

---

## Get in touch

[Portfolio](https://hariharanat.vercel.app) · [LinkedIn](https://www.linkedin.com/in/hari0701) · [Email](mailto:hari07.at@gmail.com)
