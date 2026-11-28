### Hi, I'm Sujal

I'm a full-stack engineer based in Delhi. I build products end to end with React, Next.js, Node.js and TypeScript, and I bring in LLMs where they actually help: speech-to-text, structured extraction, RAG, agents and MCP servers.

Associate at **PwC**, previously Software Engineer at **Accenture**.

[heysujal.dev](https://heysujal.dev) · [LinkedIn](https://www.linkedin.com/in/heysujal) · [sujalgupta6100@gmail.com](mailto:sujalgupta6100@gmail.com)

---

### Things I've built

**[MegaCSV](https://megacsv.com)** · [source](https://github.com/heysujal/megacsv-oss)<br>
Opens CSV files too big for Excel, right in the browser. Nothing is uploaded.<br>
**A 20 GB file with 192 million rows, opened on an 8 GB laptop.** Excel stops at 1 million. The parser is Rust compiled to WebAssembly and reads about 1 GB/s.<br>
<sub>Rust · WebAssembly · TypeScript · Cloudflare Workers</sub>

**[Delhi Plywood House](https://delhiplywood.com)**<br>
The website for my father's plywood shop, with material calculators and call and WhatsApp tracking.<br>
**Google impressions grew 100× in two months**, from about 260 a month to 27,500 in November 2026, and clicks grew 70×. Pages rank at an average position of 7, and **39 customers have tapped to call or WhatsApp the shop** straight from the site.<br>
<sub>Next.js · TypeScript · Tailwind CSS · SEO</sub>

**[IncreasePDF](https://increasepdf.com)**<br>
Resizes a PDF or photo to the exact KB an exam or job form asks for. Files never leave the device.<br>
**350+ files resized and downloaded by people in 36 countries**, with no upload and no signup.<br>
<sub>Astro · React · TypeScript · pdf-lib · Cloudflare Workers</sub>

**Bol Kar Parchi** · private<br>
My father sends a Hindi voice note on WhatsApp and gets a typed bill back.<br>
It understands Hindi fractions like *sava*, *sade* and *paune*. If the items don't add up to the total he says out loud, it finds the misheard number and fixes it. **24 eval cases built from real voice notes must pass before every deploy.**<br>
<sub>TypeScript · Groq Whisper · Sarvam AI · WhatsApp Cloud API · Railway</sub>

**[DrSpectra](https://drspectra.com)** · private<br>
Clinic management and an online store for an audiology clinic.<br>
**Live in production with 480+ diagnostic records.** It has bookings, Razorpay payments, a 10-module admin panel and a tinnitus self-test that builds its PDF report in the browser.<br>
<sub>React · Node.js · MongoDB · Razorpay</sub>

#### Browser extensions

| | |
|---|---|
| **[ms-clarity-backfill](https://github.com/heysujal/ms-clarity-backfill)** | Microsoft Clarity's API only returns the last 3 days. This gets your **full history**, and its MCP server lets Claude answer questions about it. |
| **[Copy as Markdown](https://github.com/heysujal/reddit-yt-in-markdown-chrome-extension)** | Turns a Reddit thread or YouTube video, **with every comment**, into Markdown you can paste into an LLM. |

#### More

| | |
|---|---|
| **[PDFAsk](https://pdfask.vercel.app)** | Ask questions about any PDF. A queue-based RAG pipeline with BullMQ workers, Gemini embeddings and Qdrant. |
| **[Eisenhower Matrix](https://eisenhowermatrixtodo.com)** | A to-do app that sorts tasks by urgent and important. No signup, in 10 languages, **used in 10 countries**. |
| **[Stormdraw](https://stormdraw.vercel.app)** | A multiplayer whiteboard with WebSockets and private rooms. |
| **Pulse Check** | Reads heart rate and breathing rate from a 30-second phone-camera scan. |
| **One-Hit Samurai** | An online duel game for up to 8 players, peer to peer over WebRTC. |

---

### Open source

- **GitLab Hackathon, October 2024: 2nd place.** I got 17 merge requests merged across GitLab, the GitLab Web IDE, the Gemnasium analyzer and GitLab's contributor tools. [Hackathon profile](https://contributors.gitlab.com/users/heysujal?fromDate=2024-10-14&toDate=2025-04-11).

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

- **Other merged pull requests**

  **facebook/docusaurus**
  - [#9183](https://github.com/facebook/docusaurus/pull/9183) Make code block language names case-insensitive. Shipped in v3.0.0.
  - [#9065](https://github.com/facebook/docusaurus/pull/9065) Update the link for commonly used languages

  **excalidraw/excalidraw**
  - [#9279](https://github.com/excalidraw/excalidraw/pull/9279) Stop the search menu from opening over an open dialog

  **signalapp/Signal-Desktop**
  - [#5412](https://github.com/signalapp/Signal-Desktop/pull/5412) Unescape HTML entities in link previews

  **python/typeshed**
  - [#10327](https://github.com/python/typeshed/pull/10327) Add `_file` to `SpooledTemporaryFile` in `tempfile.pyi`

  **sigstore/fulcio**
  - [#1980](https://github.com/sigstore/fulcio/pull/1980) Mark the principal and issuer classes in `pkg/identity` as deprecated

  **litmuschaos/litmus-go**
  - [#732](https://github.com/litmuschaos/litmus-go/pull/732) Add `openssh-clients` to the Dockerfile
  - [#730](https://github.com/litmuschaos/litmus-go/pull/730) Use `revertErr` instead of `err`

  **freeCodeCamp/freeCodeCamp**
  - [#42515](https://github.com/freeCodeCamp/freeCodeCamp/pull/42515) Rename "APIs and Microservices" to include "Backend"
  - [#42140](https://github.com/freeCodeCamp/freeCodeCamp/pull/42140) Fix a typo in the APIs and Microservices projects intro

  **json-schema-org**
  - [tour#94](https://github.com/json-schema-org/tour/pull/94) Add a link checker report GitHub Action
  - [website#1222](https://github.com/json-schema-org/website/pull/1222) Add swift-json-schema to the tooling data
  - [website#1176](https://github.com/json-schema-org/website/pull/1176) Add the Cookpad case study
  - [website#987](https://github.com/json-schema-org/website/pull/987) Add justinrainbow/json-schema to the tooling page

  **TheAlgorithms/C-Plus-Plus**
  - [#1558](https://github.com/TheAlgorithms/C-Plus-Plus/pull/1558) Add DNF sort
  - [#2486](https://github.com/TheAlgorithms/C-Plus-Plus/pull/2486) Update the CMake version

  **azouaoui-med/react-pro-sidebar**
  - [#143](https://github.com/azouaoui-med/react-pro-sidebar/pull/143) Remove an extra closing parenthesis

  **EddieHubCommunity/good-first-issue-finder**
  - [#358](https://github.com/EddieHubCommunity/good-first-issue-finder/pull/358) Trim the search string before searching

---

### What I work with

**Frontend:** React, Next.js, TypeScript, Astro, Tailwind CSS<br>
**Backend:** Node.js, Express, PostgreSQL, MongoDB, Prisma, Redis, BullMQ, WebSockets<br>
**AI:** RAG, Qdrant, Gemini, Groq, speech-to-text, LLM evals, MCP, LangChain<br>
**Systems and infra:** Rust, WebAssembly, Docker, Cloudflare Workers, Vercel, Railway, AWS

<p align="right"><img src="https://komarev.com/ghpvc/?username=heysujal&label=profile%20views&color=7c3aed&style=flat" alt="Profile views"></p>
