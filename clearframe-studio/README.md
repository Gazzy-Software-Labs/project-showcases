# ClearFrame Studio

**Video analysis and restoration that measures what it changed, and leaves AI-origin disclosure labels exactly as they were.**

Upload a short clip. ClearFrame analyses it frame by frame and picks a restoration profile from what it measures. It then checks its own result, steps down to a gentler profile if the first one did more harm than good, and gives you a provenance report showing every operation.

> **Status:** v10, private beta with owner-only access.

> **Showcase.** The source code is private. This page covers what the product does, how it is built and how it was tested. A live walkthrough and code access are available to prospective clients on request: [gazzylabs@gmail.com](mailto:gazzylabs@gmail.com).

---

## Skills demonstrated

| Area | What this project shows |
|---|---|
| **Video processing** | ffmpeg and OpenCV pipeline: validation, frame analysis (scene cuts, blur, noise, blockiness), restoration profiles |
| **Measurement-driven automation** | The `auto` profile picks a profile from measurements, checks its own result, and steps down when it did more harm than good |
| **Responsible AI** | Detects AI-origin disclosure labels and preserves them pixel for pixel, with an honest provenance report (C2PA presence, SynthID not verified) |
| **Backend & operations** | FastAPI on a private Hugging Face Space (CPU processing) behind a Netlify proxy, a job queue, shared daily quotas with refunds, durable state, uptime checks |
| **Quality** | 186/186 backend tests on the remote processor, frontend and no-video suites in CI, documented releases and audits |

## Screenshot

![ClearFrame studio: upload panel and restoration profiles (Analyse only, Light, Standard, Strong), with "Disclosure labels are detected and kept"](screenshots/studio.png)

*The live studio interface (v10).*

## The problem

Short clips from phones, messaging apps and AI video generators often arrive noisy or blocky from compression. The usual fixes are one-click "enhance" filters, and they have two problems:

1. **They don't show what they did.** Heavy denoising and sharpening can make a clip worse (smeared texture, haloes), and nothing tells you so.
2. **They don't respect provenance.** Many AI-generated videos carry a visible disclosure label, such as the Gemini/Veo sparkle or corner text naming the generator. Whole-frame filters blur or alter these labels, and re-encoding silently drops embedded C2PA content credentials.

ClearFrame treats restoration as a measured experiment with a report, not a black box.

## How it works

### Processing pipeline

Each job runs this pipeline (`process_job` in `backend/service.py`):

```mermaid
flowchart TD
    U["Upload<br/>MP4 / MOV / WEBM"] --> V{"Validate with ffprobe<br/>≤15 s, ≤50 MB, below 4K,<br/>8-bit SDR, ≤60 fps"}
    V -- rejected --> R["Clear error, no charge"]
    V --> N["Normalize"]
    N --> D["Detect stationary marks<br/>glyph matcher on persistent edges<br/>+ EasyOCR for generator names"]
    D --> A["Analyse up to 120 frames<br/>scene cuts · blur · noise ·<br/>blockiness · temporal change"]
    A --> C["Classify labels<br/>AI-origin disclosure labels are protected"]
    C --> P{"Profile"}
    P -- auto --> CH["Choose from measured<br/>noise and blockiness"]
    P -- "none / light / standard / strong" --> F
    CH --> F["Restore with ffmpeg filters<br/>label boxes copied back from the source"]
    F --> M["Measure effect<br/>same frames, before vs after"]
    M -- "auto: worse or trade-off<br/>(at most 2 retries)" --> L["Step to a lighter profile"]
    L --> F
    M --> Q["Output checks<br/>dimensions · A/V sync ·<br/>label preservation"]
    Q --> PR["Provenance report<br/>SHA-256 in/out · operations ·<br/>C2PA status · SynthID not verified"]
    PR --> OUT["Download MP4<br/>+ analysis, quality and provenance JSON"]
```

| Stage | Module | What it does |
| --- | --- | --- |
| Validation | `backend/core.py` `metadata` | Checks container, duration, resolution, frame rate, rotation and colour format with ffprobe. HDR and high bit depth are rejected, not silently reduced. |
| Detection | `backend/core.py`, `backend/star_detector.py` | Runs multi-scale four-point glyph matching on edges that persist across 9 sampled frames, plus EasyOCR for recurring corner text naming a generator (`BRANDS`). |
| Analysis | `backend/analysis.py` | Measures scene cuts (HSV histogram distance; cuts between samples are placed on their exact frame), blur (Laplacian variance), noise (robust high-pass spread), blockiness (8×8 boundary ratio) and temporal consistency. Writes per-frame JSON. |
| Restoration | `backend/profiles.py` | Applies classical ffmpeg filters only (`hqdn3d`, `deblock`, gentle `unsharp`, optional Lanczos upscale). Disclosure-label regions are overlaid from the source on every frame, on even-aligned boxes so 4:2:0 chroma is copied whole. There is no frame interpolation, because it invents motion. |
| Effect measurement | `backend/analysis.py` `compare` | Measures noise, blockiness and edge sharpness on the same frames before and after, and returns a verdict of `helped`, `trade-off`, `little effect` or `worse`. Upscaled outputs are compared against a source put through the same resampling, so resizing alone is not credited as denoising. |
| Provenance | `backend/provenance.py` | Reports input and output hashes, the full operation list, per-label worst-frame difference against the source, and C2PA presence (detected, never claimed as valid). SynthID is always reported as "not verified". |

### Hosting architecture

```mermaid
flowchart LR
    B["Browser"] -->|"static files and /api/*"| N["Netlify<br/>public/"]
    N -->|"proxy (netlify.toml)"| S["Private Hugging Face Space<br/>FastAPI + Gradio shell"]
    S --> W["Single worker thread<br/>1 running + up to 7 waiting"]
    W --> FF["ffmpeg / OpenCV<br/>analysis + profiles"]
    S --> DB[("SQLite state, mirrored<br/>to a private persistent bucket")]
    S -.->|"research checks only"| G["ZeroGPU ProPainter<br/>CPU fallback"]
    GH["GitHub Actions"] -->|"uptime check every 30 min"| N
```

- **Frontend:** a framework-free static site in `public/`, deployed to Netlify. `netlify.toml` proxies `/api/*` to the Space and sets a strict Content-Security-Policy and other security headers. `vercel.json` is an equivalent static config for Vercel.
- **Backend:** `hf-space/production_app.py` mounts the API from `backend/service.py` at `/api`. Job and session state live in a SQLite-backed `DurableStore` (`backend/durable_store.py`) that is mirrored to a private bucket, so queued work survives restarts. Model weights are pinned by size and SHA-256 and checked at every startup (`hf-space/runtime_setup.py`).
- **CI and monitoring:** `.github/workflows/ci.yml` runs the no-video tests and a `compileall` parse check on every push. `.github/workflows/uptime.yml` polls `/api/live` every 30 minutes, and a failed run emails the repository owner.
- **Legacy processors:** `backend/modal_app.py` (Modal, now disabled) and `remote/ClearFrame-Free-Colab.ipynb` (Colab) are kept for reference.

### Access, quotas and queueing

| Concern | Behaviour |
| --- | --- |
| Access | **Owner-only by default.** The owner key is exchanged once for a `Secure`, `HttpOnly`, `SameSite=Lax` session cookie that lasts 30 days. The key is never stored in the frontend or the database. Failed sign-ins are limited to 20 per 10 minutes, but the correct key always works, so the owner cannot be locked out. |
| Visitor mode | Off unless `CLEARFRAME_VISITORS=on`. Visitors get an automatic browser session with its own daily allowance (`CLEARFRAME_VISITOR_DAILY_LIMIT`, default 2) inside the shared daily limit. They can never see the owner's or other visitors' jobs. This stops casual over-use, not a script that keeps opening new sessions. See docs/VISITOR_ACCESS.md. |
| Daily quota | Shared per UTC day (`CLEARFRAME_DAILY_LIMIT`; code default 100, and the documented deployment uses 5). Quota is charged under a lock when an upload is accepted. |
| Refunds | Failed jobs, and jobs that time out, are refunded, up to 5 refunds per UTC day, so a clip built to fail cannot run for free forever. If a worker finishes a job after it was timed out and refunded, the late result is discarded rather than reviving a charged success. |
| Queue | One worker processes clips in order. `CLEARFRAME_MAX_QUEUE` (default 8) caps the clips in the system, counting the one being processed, so one runs while up to seven wait, and the status endpoint reports each one's queue position. When the queue is full, uploads get `429` with `Retry-After`. While the worker is down, new uploads get `503` before any quota is charged. |
| Timeouts | Queued clips may wait up to 1 hour. Processing time counts from when processing starts: 25 minutes, or 1 hour for `auto`, which may run up to three restores. |
| Retention | Results expire after 24 hours and are removed by the worker's expiry loop. |

## Features

- **Auto profile:** chooses `none`, `light`, `standard` or `strong` from the source's measured noise and blockiness. It then verifies the result and backs off if the restoration hurt. Every decision is recorded in the operation log.
- **Manual profiles** and optional Lanczos upscaling to 720, 1080, 1440 or 2160 lines.
- **Disclosure-label preservation:** detected AI-origin labels are never passed to any filter. Their pixels are copied from the source, and preservation is measured and reported.
- **Technical analysis:** a summary plus a collapsible frame-by-frame table covering scene cuts, blur, noise, blockiness, temporal consistency, resolution and aspect ratio.
- **Provenance report:** input and output SHA-256 hashes, the operation list, C2PA presence for input and output, A/V sync drift and per-label preservation. The job message warns when the source's C2PA credential cannot be carried over.
- **Faithful export:** keeps native dimensions, original frame timestamps (including variable frame rate) and audio. AAC, MP3 and ALAC audio is copied; other audio is converted to high-bitrate AAC.
- **Resilient sessions:** recent projects, upload recovery after a reload or a lost acknowledgement, and authenticated range requests for playback and download.
- **Responsive and accessible UI:** checked at phone and desktop widths, with automated accessibility scans in the audit tooling (docs/audits/RESPONSIVE_UI_AUDIT.md).

## Measured results

These figures are taken from the repository's own records and cite their source. Video-dependent tests run on the remote Space, not locally.

**Owner's real clip** (1280×720, 10 s, 24 fps, 240 frames, `standard` profile, 22 November 2026). Source: V10_CHANGELOG, real-clip result.

| Measure | Result |
| --- | --- |
| End-to-end time, including upload and download | about 50 s |
| Frames, size, timestamps, audio | 240 frames at 1280×720, timestamps kept, AAC packets kept |
| A/V drift | 0.0 s |
| Disclosure sparkle (confidence 0.956, found in 9/9 sampled frames) | mean difference from source **0.87**, worst frame **1.42** grey levels (limit 6): preserved |
| C2PA | input `present-unverified`, output `absent` (re-encoding drops it, and the job says so) |
| Effect verdict | `little effect`: noise 0.59 → 0.45, edges +3%. The clip was already clean, so `none` or `light` is the sensible choice |

**Label preservation and effect tests** (remote suite). Source: V10_CHANGELOG, testing report and measured effect.

| Case | Result |
| --- | --- |
| Label region under every profile (`none` to `strong`) | worst-frame difference 0.97–1.02 levels (codec error only); label re-detected in place |
| "Sora" caption under `strong` | protected difference 0.81, against 2.8 unprotected |
| Noisy clip, `strong` | `helped`: noise −42%, edges −8% |
| MPEG-4 at q31, `standard` | `helped`: blockiness 1.31 → 0.60 |
| Gaussian blur σ4 | correctly flagged `trade-off`: edges −58% |
| Upscale only | `little effect` (resampling is not credited as denoising) |

**Test suites:**

| Suite | Where it runs | Latest recorded result |
| --- | --- | --- |
| Full backend suite, 186 tests in `tests/` (`tools/run_hf_checks.py` → `/api/checks/backend`) | private Space (video fixtures, ffmpeg, models) | **186/186**, recorded in the message of commit `61a0bd6` (23 November 2026). The docs last recorded 178/178 |
| Frontend unit tests (`npm test`) | local and CI | **19/19** |
| No-video Python tests (the CI set) | local and CI | **59 passed, 3 skipped** of 62 (the 3 skips are video probes reserved for the remote processor) |


## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript (ES modules), no build step; Node's built-in test runner; Playwright and axe-core for browser and accessibility audits |
| API | Python 3.10, FastAPI, signed upload tickets, HMAC-protected internal worker route |
| Video | FFmpeg / ffprobe, OpenCV, NumPy |
| Detection | Custom glyph matcher, EasyOCR |
| Research models | ProPainter (PyTorch) on Hugging Face ZeroGPU with CPU fallback |
| Hosting | Netlify (frontend and `/api` proxy), private Hugging Face Space (Gradio SDK) with a persistent bucket; Modal (legacy) |
| CI/CD | GitHub Actions (tests, `compileall`, 30-minute uptime check) |

## Testing

Last local run (8 December 2026, Windows, Python 3.10.11, Node 26):

- `npm test`: **19/19 passed**.
- CI Python set: **62 tests, 59 passed, 3 skipped**. The skips are the `RealProbe` video checks, which run only on the Space by design.
- The pure-NumPy `tests/test_quality.py` (6/6) and the three no-video tests in `tests/test_queue.py` (3/3) also passed.
- In total, 71 of the 186 collected Python tests ran: 68 passed and 3 were skipped. The other 115 encode or decode video with ffmpeg or OpenCV, or exercise the research models, so by project rule they run only on the remote Space.

## Responsible use

- **ClearFrame does not remove watermarks or AI-origin labels.** As of v10, detected AI-origin disclosure labels are never removed, covered or altered: their pixels are copied from the source, and the report measures that they were kept. Marks the detector does not recognise are not removed either, because v10 removes nothing.
- **Provenance is reported honestly.** C2PA manifests are detected, not validated. Re-encoding cannot carry a signed manifest into the output, so the job says so and advises keeping the original. Invisible watermarks such as SynthID cannot be checked, and no claim is made about them.
- **Process only footage you own or have the rights to use.** Restoration changes pixels across the whole frame, and every report says `modified: true`.
- ClearFrame is not affiliated with Google or any other company whose generator name it recognises.

---

<p align="center">
  Designed and built by <a href="https://github.com/Gazzy-Software-Labs"><strong>Gazzy Software Labs</strong></a> · <a href="mailto:gazzylabs@gmail.com">gazzylabs@gmail.com</a><br>
  <sub><a href="../README.md">← All project showcases</a></sub>
</p>
