<div align="center">

# Project Showcases

**Production work from [Gazzy Software Labs](https://github.com/Gazzy-Software-Labs), whose source code stays private.**

Each showcase explains what the product does, how it is built, how it handles security and failure, and how it was tested, with real screenshots and measured results.

</div>

---

| | Project | What it is | Stack |
|---|---|---|---|
| 🛰️ | **[NetDash](netdash/README.md)** | Network monitor that tells you *what* broke, *where* (your network or your ISP) and *what to do*. In production 24/7. | React PWA · Netlify Functions · Supabase · Python · Telegram |
| 🌍 | **[GeoCheck](geocheck/README.md)** | Checks how a website responds from other countries: reachability, speed, redirects, CDN edge and SSL, through real proxy locations. | FastAPI · SQLite · vanilla JS PWA · Docker · Railway |
| 🎞️ | **[ClearFrame Studio](clearframe-studio/README.md)** | Video restoration that measures what it changed, and keeps AI-origin disclosure labels exactly as they were. | Python · ffmpeg · OpenCV · FastAPI · Hugging Face Spaces · Netlify |

## 🛰️ NetDash

<a href="netdash/README.md"><img src="netdash/docs/screenshots/overview.png" alt="NetDash dashboard: status, uptime, latency and per-access-point heartbeat bars" width="100%"></a>

Diagnoses 15+ failure classes with evidence and next steps, watches from inside and outside the network, and gives visitors a redacted view. **[Read the showcase →](netdash/README.md)** · **[Code highlights →](netdash/docs/HIGHLIGHTS.md)**

## 🌍 GeoCheck

<a href="geocheck/README.md"><img src="geocheck/screenshots/results-desktop.png" alt="GeoCheck results: reachable from 10 of 10 locations, with timings, CDN and certificate expiry" width="100%"></a>

One click tests a page from every proxy location plus the server itself. It has a public tester, an admin dashboard, a bandwidth guard that protects the proxy plan, and 89 automated tests. **[Read the showcase →](geocheck/README.md)**

## 🎞️ ClearFrame Studio

<a href="clearframe-studio/README.md"><img src="clearframe-studio/screenshots/studio.png" alt="ClearFrame studio interface: upload panel and restoration profiles" width="100%"></a>

Analyses a short clip frame by frame and picks a restoration profile from what it measures. It checks its own result, steps down when a profile does more harm than good, and reports every operation. The full backend suite passes 186/186 on the remote processor. **[Read the showcase →](clearframe-studio/README.md)**

---

## Why showcases?

Client and product code stays private, but a showcase can still prove the work is real. Each one is written from the actual repository and cites measured results, not estimates.

**Want a walkthrough of the live system or access to the code?** Email [gazzylabs@gmail.com](mailto:gazzylabs@gmail.com).

<p align="center">
  <a href="https://github.com/Gazzy-Software-Labs"><strong>Gazzy Software Labs</strong></a> · Full-stack engineering, automation and DevOps
</p>
