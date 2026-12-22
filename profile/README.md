# AutoMKS

**Zero-upload, ad-free developer studios, automation workbenches, and browser utilities.**

AutoMKS is a suite of 16 browser-native web apps built to handle sensitive code, PDFs, spreadsheets, APIs, media, and security tokens **100% locally on your device**. Powered by WebAssembly (WASM), DuckDB-Wasm, Pyodide, FFmpeg WASM, Web Crypto, HTML5 Canvas, and WebRTC, every core workflow runs inside your browser's memory—with no accounts, no paywalls, no watermarks, and no file uploads to AutoMKS servers.

[Explore the Hub](https://automks.com/) · [Browse All 16 Apps](https://automks.com/apps/) · [Privacy & Methodology](https://automks.com/methodology/) · [Local Backup & Restore](https://automks.com/backup/) · [Contact](https://automks.com/contact/)

## Why AutoMKS Exists

Most everyday engineering and office tasks shouldn't require handing sensitive files to a third-party server. Whether you're decoding a production JWT, redacting a contract PDF, querying a confidential CSV, or testing a Power Automate expression, you shouldn't have to choose between installing heavy desktop software or pasting private data into ad-filled websites.

AutoMKS brings those tools together into fast, focused browser tabs that respect your data by design. Open a tab, do the work locally, and close it knowing zero bytes left your machine.

## Flagship Studios

### [AutoMKS Code](https://code.automks.com/) — 21-Language WASM Compiler & Jupyter Notebook
Write and run Python 3.12, Jupyter Notebooks, PostgreSQL 16, DuckDB, Java 21, Go, C/C++, Bash, R, and live HTML/CSS/JS directly in your browser. Mount local CSV or JSON files into virtual memory, preview web output with 0 ms latency, and export results without spinning up a cloud sandbox.

### [AutoMKS Lab](https://lab.automks.com/) — Serverless API, Cloud & LLM Engineering Lab
An all-in-one browser workbench for backend, DevOps, and cloud engineers. Convert cURL commands to JavaScript, Python, or PowerShell, test JSONPath and Azure CLI JMESPath queries, inspect HAR network waterfalls, mock HTTP responses, test WebSockets/SSE, and debug webhooks or Docker/CI configs.

### [AutoMKS Data](https://data.automks.com/) — DuckDB-Wasm, Parquet & Python Data Studio
Query local Parquet, CSV, JSON, and NDJSON files with full DuckDB SQL right in browser RAM. Profile schemas with automatic PII flagging, diff Excel and CSV spreadsheets, explain complex Excel formulas, format SQL across five dialects, and run Pyodide Python scripts without uploading company datasets.

### [AutoMKS PDF](https://pdf.automks.com/) — Zero-Upload PDF Suite & Local OCR
Merge, split, rotate, compress, watermark, sign, and fill AcroForm PDFs completely offline. Includes a **True Raster Visual Redactor** (flattening pages so masked text cannot be copied or searched) and **Local Browser OCR** powered by Tesseract WASM—built for tax returns, contracts, and internal documents that should never touch a cloud server.

### [AutoMKS Power](https://power.automks.com/) — Power Platform, SharePoint & RPA Studio
Purpose-built for Microsoft Power Platform and RPA developers. Compose Power Automate WDL expressions interactively, build SharePoint REST and Microsoft Graph OData filters, generate nullable-safe Parse JSON schemas, design Teams Adaptive Cards, test Power Fx, and audit Solution `.zip` packages.

### [AutoMKS Vault](https://sec.automks.com/) — Offline Security & Web Crypto Workbench
Keep secrets off third-party sites. Decode JWT claims offline, generate Ed25519 and RSA SSH keys, scrub PII and API keys from logs before pasting them into AI tools, encrypt payloads with AES-256-GCM, inspect X.509 SSL certificates and EML SPF/DKIM headers, and debug TOTP 2FA tokens using your browser's native Web Crypto API.

## Privacy-First Browser Alternatives

If you're looking for a free, no-signup, or zero-upload browser alternative for everyday workflows, here is how AutoMKS maps to common tools:

| If You're Looking For an Alternative To... | Try AutoMKS | What's Different |
|---|---|---|
| **iLovePDF, Smallpdf, Adobe Acrobat Online** | **[AutoMKS PDF](https://pdf.automks.com/)** | 0 bytes uploaded; true raster redaction & local Tesseract OCR |
| **Replit, Programiz, quick Google Colab runs** | **[AutoMKS Code](https://code.automks.com/)** | 21 WebAssembly runtimes & Jupyter locally with no login |
| **Postman (quick requests), Webhook.site, curlconverter** | **[AutoMKS Lab](https://lab.automks.com/)** | 31 API, HAR, JSONPath, and DevOps tools in one tab |
| **Online Parquet/CSV viewers, Mockaroo, SQL formatters** | **[AutoMKS Data](https://data.automks.com/)** | DuckDB-Wasm SQL, PII profiling & Excel diff in browser RAM |
| **jwt.io, online SSL/TOTP/HMAC/secret tools** | **[AutoMKS Vault](https://sec.automks.com/)** | 100% local Web Crypto execution + AI prompt PII scrubber |
| **CloudConvert, Ezgif, online EXIF/QR tools** | **[AutoMKS Studio](https://studio.automks.com/)** | Client-side FFmpeg WASM audio/video/GIF processing |
| **Zety, Resume.io, Novoresume** | **[AutoMKS CV](https://cv.automks.com/)** | 7 ATS templates, JD matcher & clean PDF export with no paywall |
| **Snapdrop, PairDrop, AirDrop (cross-platform)** | **[AutoMKS LocalDrop](https://localdrop.automks.com/)** | Direct peer-to-peer WebRTC file transfers with no cloud storage |
| **Splitwise, Tricount** | **[AutoMKS Splittr](https://splittr.automks.com/)** | No accounts, no daily expense limits, stored locally |
| **Personal Trello boards, Pomofocus, Noisli** | **[AutoMKS Focus](https://focus.automks.com/)** | Local Kanban, Pomodoro timer & ambient audio in one tab |
| **Wheel of Names, quick tournament brackets** | **[AutoMKS Decide](https://decide.automks.com/)** | Ad-free spin wheels, brackets & polls |

## Full Ecosystem Directory (All 16 Apps)

### Developer & Data
| App | Best For | Key Capabilities |
|---|---|---|
| **[AutoMKS Code](https://code.automks.com/)** | Running code & notebooks offline | 21 WebAssembly runtimes, Jupyter Notebook, PostgreSQL 16, virtual local files |
| **[AutoMKS Lab](https://lab.automks.com/)** | API, cloud & DevOps debugging | cURL converter, JSONPath/JMESPath, HAR inspector, WebSocket/SSE, mock HTTP, Docker & CI tools |
| **[AutoMKS Data](https://data.automks.com/)** | Local SQL & dataset inspection | DuckDB-Wasm SQL, Parquet/NDJSON viewer, Pyodide Python, Excel/CSV diff, PII profiler |
| **[AutoMKS Flow](https://flow.automks.com/)** | Architecture & process mapping | Interactive workflow canvas, Mermaid diagram editor, clean diagram exports |

### Automation & Security
| App | Best For | Key Capabilities |
|---|---|---|
| **[AutoMKS Power](https://power.automks.com/)** | Power Automate, SharePoint & RPA | Interactive WDL builder, OData filters, Adaptive Cards, Power Fx tester, Solution `.zip` auditor |
| **[AutoMKS Vault](https://sec.automks.com/)** | Everyday AppSec & cryptography | Offline JWT decoder, AES-256-GCM, SSH keys, PII & secret scrubber, X.509, EML, CSP, TOTP |

### Documents & Media
| App | Best For | Key Capabilities |
|---|---|---|
| **[AutoMKS PDF](https://pdf.automks.com/)** | Private document workflows | Merge, split, true raster redaction, sign & stamp, AcroForm filler, local Tesseract OCR |
| **[AutoMKS Studio](https://studio.automks.com/)** | Client-side media editing | FFmpeg WASM video/audio conversion, GIF maker, EXIF metadata cleaner, QR generator |
| **[AutoMKS CV](https://cv.automks.com/)** | Job search & resume tailoring | 7 ATS-friendly templates, custom section headers, job description matcher, cover letters |

### Everyday Productivity & Utilities
| App | Best For | Key Capabilities |
|---|---|---|
| **[AutoMKS LocalDrop](https://localdrop.automks.com/)** | Instant device-to-device sharing | Direct peer-to-peer WebRTC file transfers with no cloud relay storage |
| **[AutoMKS Splittr](https://splittr.automks.com/)** | Group trips & shared expenses | Fast bill splitting and settlement summaries stored locally |
| **[AutoMKS Focus](https://focus.automks.com/)** | Deep work sessions | Local Kanban boards, Pomodoro timer, and built-in ambient audio |
| **[AutoMKS Habit](https://habit.automks.com/)** | Personal tracking & freelancing | Habit streaks, time tracking, and instant client PDF invoices |
| **[AutoMKS Decide](https://decide.automks.com/)** | Quick team & group choices | Spin wheel, tournament brackets, and lightweight polls |
| **[AutoMKS Arcade](https://arcade.automks.com/)** | Quick offline breaks | 22 lightweight, ad-free browser games that work offline |
| **[AutoMKS Tube](https://tube.automks.com/)** | Focused video watching | Clean, distraction-free player interface |

## How Privacy & Local-First Execution Work

- **Zero server uploads for core processing:** Files, spreadsheets, PDFs, source code, and cryptographic keys stay in your browser's RAM. You can verify this in real time using the built-in **Network Monitor** on [automks.com](https://automks.com/) or your browser's DevTools Network tab.
- **No friction, ever:** No login walls, no trial limits, no watermarks on exported files, and no ad trackers.
- **Portable by default:** Your settings and workspaces live in your browser and can be exported or restored anytime as portable JSON via [automks.com/backup](https://automks.com/backup/).
- **Tested before every release:** Every app in the suite runs automated unit tests, SEO/accessibility checks, and responsive browser verification before deployment.

## Feedback & Suggestions

Found a bug, want a new workflow added to one of the studios, or have a privacy question? Reach out anytime at **[automks.com/contact](https://automks.com/contact/)** or read how everything is built under the hood at **[automks.com/methodology](https://automks.com/methodology/)**.
