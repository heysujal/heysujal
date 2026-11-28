### Hi, I'm Sujal

I'm a full-stack engineer in Delhi. I build products end to end with React, Next.js, Node.js and TypeScript, and I add LLMs where they do real work: speech-to-text, structured extraction, RAG, agents and MCP servers.

I'm an Associate at **PwC**, working on MERN and AI features for an internal platform. Before that I spent three years at **Accenture**. There I rebuilt the mortgage, borrowing and overpayment calculators of a large UK bank, used by 1.3M+ active customers, and led the work that connected Accenture's in-house AI agent to internal apps.

[heysujal.dev](https://heysujal.dev) · [LinkedIn](https://www.linkedin.com/in/heysujal) · [sujalgupta6100@gmail.com](mailto:sujalgupta6100@gmail.com)

---

### Things I've built

**[MegaCSV](https://megacsv.com)** · [source](https://github.com/heysujal/megacsv-oss)<br>
Opens CSV files too big for Excel in the browser. Nothing is uploaded.
- Excel stops at 1,048,576 rows. MegaCSV has opened a 20 GB file with 192 million rows on an 8 GB MacBook Air, using a few hundred MB of memory.
- The parser is written in Rust and compiled to WebAssembly. It reads about 1 GB/s and shows the first rows in 0.1 s.
- You can find, filter, sort and group across the whole file, then export only the rows you need back to Excel.

`Rust` `WebAssembly` `TypeScript` `Cloudflare Workers`

**Bol Kar Parchi: voice notes in, bills out, on WhatsApp** · private<br>
My father runs a plywood shop. He sends a Hindi voice note like *"8x4 18mm ki 10 ply, 17250 … kiraya 250 … total 25,600"* and gets a typed bill image back on WhatsApp.
- I compared Groq Whisper and Sarvam (built for Indian speech) on his real voice notes, and both now sit behind one switch.
- The extraction prompt reads Hindi fractions (*sava*, *sade*, *paune*) and checks the line items against the total he says out loud. If one misheard number explains the gap, it fixes that number and says why.
- 24 eval cases built from real transcripts run before every deploy. If one fails, the deploy stops.
- Edits work the same way as orders: *"plywood 7950 ka tha"* or *"fevicol hata do"*.

`TypeScript` `Express` `Groq` `Sarvam AI` `WhatsApp Cloud API` `Satori` `libSQL` `Railway`

**[ms-clarity-backfill](https://github.com/heysujal/ms-clarity-backfill)**<br>
Microsoft Clarity's export API only returns the last 1 to 3 days, with 10 requests a day. This tool gets your full history.
- A Chrome extension saves the data the Clarity dashboard already loads, for any date range, without sending extra requests.
- An MCP server lets Claude, or any MCP client, answer questions about that data.

`Chrome Extension (MV3)` `MCP` `TypeScript`

**[PDFAsk](https://pdfask.vercel.app)** · [source](https://github.com/heysujal/pdf-rag-app)<br>
You upload a PDF and ask questions about it. Uploads go into a BullMQ queue. A worker splits each PDF into chunks, embeds them with Gemini and stores them in Qdrant, and answers come from the chunks that match the question. The server, worker, Redis and Qdrant each run in a Docker container.

`Node.js` `BullMQ` `Redis` `Qdrant` `Gemini` `LangChain` `Docker`

**[DrSpectra](https://drspectra.com)** · private<br>
Clinic management and an online store for an audiology clinic, built from scratch and running in production with 480+ diagnostic test records. It has appointment booking, Razorpay payments, order tracking, an admin panel with 10+ modules, and a tinnitus self-test that generates its PDF report in the browser.

`React` `Node.js` `Express` `MongoDB` `TypeScript` `Razorpay`

<details>
<summary><b>More things I've built</b></summary>
<br>

| | |
|---|---|
| [IncreasePDF](https://increasepdf.com) | Resizes a PDF or photo to the exact KB an exam or job form asks for. Files never leave the device. |
| [Delhi Plywood House](https://delhiplywood.com) | Website for my father's shop, with material calculators and tracking for calls and WhatsApp enquiries. |
| [Stormdraw](https://stormdraw.vercel.app) | A multiplayer whiteboard built with WebSockets, JWT-protected rooms, Prisma and Turborepo. |
| Pulse Check | Estimates heart rate and breathing rate from a 30-second phone-camera scan using rPPG signal processing, with 44 unit tests. |
| One-Hit Samurai | An online duel game for up to 8 players, connected peer to peer over WebRTC. The host's browser runs the match. |
| [Copy as Markdown](https://github.com/heysujal/reddit-yt-in-markdown-chrome-extension) | A Chrome extension that turns a Reddit thread or YouTube video, with every comment, into Markdown you can paste into an LLM. |
| [Eisenhower Matrix](https://eisenhowermatrixtodo.com) | A to-do app with no signup, available in 10 languages. |

</details>

---

### Open source

- **GitLab Hackathon, October 2024: 2nd place.** I got 17 merge requests merged across GitLab, the GitLab Web IDE, the Gemnasium analyzer and GitLab's contributor tools. [Hackathon profile](https://contributors.gitlab.com/users/heysujal?fromDate=2024-10-14&toDate=2025-04-11).
  <details>
  <summary>All 17 merge requests</summary>

  **gitlab-org/gitlab**
  - [!171313](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/171313) Hide "Explain this code" when non-code content is selected in markdown preview
  - [!170699](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/170699) Stop the heading anchor icon getting cut off in comment preview
  - [!170689](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/170689) Move `tab-width-X` CSS classes from `utilities.scss` to `layout.scss`
  - [!170468](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/170468) Remove `log_geo_deleted_event` stubs
  - [!170300](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/170300) Convert symbol to string in `Search::Zoekt::NamespaceIndexerWorker`
  - [!170119](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/170119) Remove CSS class `border-radius-default`

  **gitlab-org/gitlab-web-ide**
  - [!393](https://gitlab.com/gitlab-org/gitlab-web-ide/-/merge_requests/393) Add `documentation` property to the `WebIdeConfigLinks` interface
  - [!391](https://gitlab.com/gitlab-org/gitlab-web-ide/-/merge_requests/391) Update test description for the `onSubmit` option
  - [!390](https://gitlab.com/gitlab-org/gitlab-web-ide/-/merge_requests/390) Rename `BaseConfigLinks` to `WebIdeConfigLinks`
  - [!387](https://gitlab.com/gitlab-org/gitlab-web-ide/-/merge_requests/387) Rename `validate` to `onSubmit`
  - [!386](https://gitlab.com/gitlab-org/gitlab-web-ide/-/merge_requests/386) Add error log in `OAuthLocalStorage.ts`

  **gitlab-org/security-products/analyzers/gemnasium**
  - [!901](https://gitlab.com/gitlab-org/security-products/analyzers/gemnasium/-/merge_requests/901) Replace deprecated `ioutil.TempDir` and `ioutil.TempFile`

  **contributors.gitlab.com** (GitLab's contributor platform)
  - [!355](https://gitlab.com/gitlab-org/developer-relations/contributor-success/contributors-gitlab-com/-/merge_requests/355) Add favicon
  - [!354](https://gitlab.com/gitlab-org/developer-relations/contributor-success/contributors-gitlab-com/-/merge_requests/354) Add issue and merge request description templates

  **gitlab-community merge-request-leaderboard**
  - [!42](https://gitlab.com/gitlab-community/community-projects/merge-request-leaderboard/-/merge_requests/42) Open user profiles in a new tab
  - [!39](https://gitlab.com/gitlab-community/community-projects/merge-request-leaderboard/-/merge_requests/39) Fix wrong serial numbers when contributor stats are expanded before loading finishes

  **gitlab-community/meta**
  - [!78](https://gitlab.com/gitlab-community/meta/-/merge_requests/78) Fix user profile link in the comment template

  </details>

- **Docusaurus:** made code block language names case-insensitive. This shipped in v3.0.0. [#9183](https://github.com/facebook/docusaurus/pull/9183)
- **Excalidraw:** stopped the search menu from opening over an open dialog. [#9279](https://github.com/excalidraw/excalidraw/pull/9279)
- **Signal Desktop:** fixed link previews so HTML entities are unescaped. [#5412](https://github.com/signalapp/Signal-Desktop/pull/5412)
- More merged work in sigstore/fulcio, python/typeshed, litmuschaos, freeCodeCamp and json-schema-org. [See all merged PRs](https://github.com/search?q=author%3Aheysujal+is%3Apr+is%3Amerged&type=pullrequests).

---

### What I work with

**Frontend:** React, Next.js, TypeScript, Tailwind CSS, Astro, Zustand, React Query, Jest<br>
**Backend:** Node.js, Express, NestJS, PostgreSQL, MongoDB, Prisma, Redis, BullMQ, WebSockets<br>
**AI:** RAG, vector databases (Qdrant), Gemini, Groq, speech-to-text, LLM evals, MCP, LangChain<br>
**Infra:** Docker, Cloudflare Workers and D1, Vercel, Railway, AWS EC2, CI/CD

<p align="center"><img src="https://komarev.com/ghpvc/?username=heysujal&label=PROFILE+VIEWS&color=7c3aed&style=for-the-badge" alt="Profile views"></p>
