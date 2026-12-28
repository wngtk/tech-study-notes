# Tony Study Notes

Static study notes for [wngtk/tech-study-notes](https://github.com/wngtk/tech-study-notes). The site title is **Tony Study Notes**. Pages are served from the `docs/` directory so the same relative links work on a local Python web server and on the GitHub project site at `/tech-study-notes/`.

The reader shell (HTML, CSS, and JavaScript) comes from [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes). This repository publishes Ssali Jonathan’s FastAPI Beyond CRUD series (26 Chinese lecture PDFs, 777 pages), Lauren Tan’s standalone talk “All Code Is Slop (Except Mine)” (1 PDF, 29 pages), Corey Schafer’s FastAPI Tutorials (19 Chinese lecture PDFs, 433 pages), Zoran Petrovic’s OAuth 2 and OIDC course with Keycloak (1 merged Chinese PDF, 35 pages), Mitchell Hashimoto’s interview “How To Be A Great Engineer In The AI Era” (1 Chinese PDF, 20 pages), Matt Palmer’s interview with Lauren Tan on software factories (1 PDF, 20 pages), Matt Pocock’s live conversation with Robert C. Martin on software fundamentals in the age of AI (1 Chinese PDF, 12 pages), the Syntax interview with Lauren Tan / Poteto, “Poteto's secret to quality AI Code” (1 Chinese PDF, 10 pages), Andrew Kelley’s standalone talk “Making Systems Programming Accessible” (1 PDF, 23 pages), Matt Pocock’s walkthrough “Watch me ship a 21,000-line feature with mattpocock/skills” (1 PDF, 32 pages), Francesco Ciulla’s standalone talk “Rust is NOT hard to learn!” (1 PDF, 26 pages), Matt Pocock’s livestream with Poteto on shipping thousands of PRs a month at SpaceX (1 PDF, 16 pages), freeCodeCamp.org’s TanStack Router Course with Tapas Adhikary (1 Chinese PDF, 33 pages), Jascha Sohl-Dickstein’s talk at the 2026 Conference on Physics and AI (1 Chinese PDF, 23 pages), Tailscale’s Infrastructure As Code series (4 Chinese lecture PDFs, 102 pages), 课代表立正’s interview with Orca CEO 梁津晶 on managing hundreds of AI agents (1 Chinese PDF, 18 pages), Matt Pocock’s *AI Coding for Real Engineers* study notes (2 Chinese PDFs, 53 pages), Lauren Tan’s Agents Masterclass livestream on running AI agents without burning credits (1 Chinese PDF, 35 pages), and Stanford CS329Z: Engineering AI Agents, Autumn 2026 (19 Chinese lecture PDFs, 1018 pages). The published catalogue is `docs/data/catalog.json`. Course records live under `content/courses/`.

## Clone and read locally

After this pull request is merged, clone the default branch `main`:

```bash
git clone https://github.com/wngtk/tech-study-notes.git
cd tech-study-notes
python3 -m http.server 8000 --directory docs
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

Before a pull request is merged, preview that branch instead of `main`. For the Stanford CS329Z notes:

```bash
git clone --branch cursor/cs329z-engineering-ai-agents-f3ca https://github.com/wngtk/tech-study-notes.git
cd tech-study-notes
python3 -m http.server 8000 --directory docs
```

From whichever clone you just made, serve the same files under the project subpath GitHub Pages uses:

```bash
mkdir -p "$HOME/tony-notes-preview"
ln -sfn "$(pwd)/docs" "$HOME/tony-notes-preview/tech-study-notes"
python3 -m http.server 8001 --directory "$HOME/tony-notes-preview"
```

Open [http://127.0.0.1:8001/tech-study-notes/](http://127.0.0.1:8001/tech-study-notes/).

Keep the server rooted at `docs/` (or at a directory whose `tech-study-notes` entry is `docs/`). Asset URLs are relative to the page, including `data/catalog.json`, `pdfs/`, `thumbnails/`, and `assets/vendor/pdfjs/`.

## GitHub Pages

`docs/.nojekyll` is present so Pages serves the files directly. Pages is already set to branch `main`, folder `/docs`. A merged change on `main` is what the live site publishes.

The published URL is [https://wngtk.github.io/tech-study-notes/](https://wngtk.github.io/tech-study-notes/).

## Licenses and attribution

- The reader shell is GNU GPL v3. See [`docs/LICENSE`](docs/LICENSE) and [`docs/ATTRIBUTION.txt`](docs/ATTRIBUTION.txt).
- PDF.js and its bundled fonts, cmaps, and WASM components keep the license files already stored under `docs/assets/vendor/pdfjs/`.
- The FastAPI Beyond CRUD lecture PDFs are study notes included for reading. They are not relicensed by `docs/LICENSE`. Leave each PDF’s bytes, filename, and source citation unchanged.
- Course and lecture citations (instructor, YouTube URL, page count) live on the course record and in `docs/data/catalog.json`.

## Current course

| Field | Value |
| --- | --- |
| Catalogue id | `fastapi-beyond-crud` |
| Lectures | 26 |
| Pages | 777 |
| PDFs | `docs/pdfs/fastapi_beyond_crud_01_…_zh.pdf` through `…_26_…_zh.pdf` |
| Thumbnails | `docs/thumbnails/*.webp`, one per lecture, named from the PDF SHA-256 prefix |
| Source course record | `content/courses/fastapi-beyond-crud/course.json` |
| Playlist | https://www.youtube.com/playlist?list=PLEt8Tae2spYnHy378vMlPH--87cfeh33P |

## Current talk

| Field | Value |
| --- | --- |
| Catalogue id | `all-code-is-slop` |
| Lectures | 1 |
| Pages | 29 |
| PDF | `docs/pdfs/all_code_is_slop_lauren_tan_zh.pdf` |
| Thumbnail | `docs/thumbnails/42a0d48e5ff88495.webp` |
| Source course record | `content/courses/all-code-is-slop/course.json` |
| Video | https://youtu.be/O_zcc6Xl12g |

The cover records the video length as 17 minutes 31 seconds and the publish time as 2026-11-15 02:30 Asia/Shanghai. The catalogue stores that length as 17 minutes and the term as 2026. It is a separate talk, not a FastAPI lecture and not a paper.

## Corey Schafer FastAPI Tutorials

| Field | Value |
| --- | --- |
| Catalogue id | `corey-schafer-fastapi-tutorials` |
| Lectures | 19 |
| Pages | 433 |
| PDFs | `docs/pdfs/corey_schafer_fastapi_01_getting_started_zh.pdf` through `corey_schafer_fastapi_19_docker_deployment_zh.pdf` |
| Source course record | `content/courses/corey-schafer-fastapi-tutorials/course.json` |
| Playlist | https://www.youtube.com/playlist?list=PL-osiE80TeTsak-c-QsVeg0YYG_0TeyXI |

This is a separate course from FastAPI Beyond CRUD. Lecture lengths in minutes are the playlist durations rounded to the nearest minute. No lecture date is recorded. The PDF filenames are English; `_zh` marks the Chinese notes. The catalogue titles stay Chinese.

## OAuth 2 and OIDC with Keycloak

| Field | Value |
| --- | --- |
| Catalogue id | `oauth2-oidc-keycloak` |
| Lectures | 1 |
| Pages | 35 |
| PDF | `docs/pdfs/oauth2_oidc_keycloak_zh.pdf` |
| Thumbnail | `docs/thumbnails/e5874261ff14c3ad.webp` |
| Source course record | `content/courses/oauth2-oidc-keycloak/course.json` |
| Lecture source | `content/courses/oauth2-oidc-keycloak/source/01_oauth2_oidc_keycloak/oauth2_oidc_keycloak_zh.tex` |
| Video | https://www.bilibili.com/video/BV1J5v4BhEay/ |

The 12 Bilibili parts were merged into one PDF, so this is one catalogue item and one course, like the standalone talk “All Code Is Slop”. The original lecturer is Zoran Petrovic; the Bilibili uploader is lmt831. The cover records the Bilibili upload date as 2025-12-29 and the combined length as about 44 minutes 29 seconds (2669 seconds). The catalogue stores that length as 44 minutes and the term as 2025. The PDF filename is English; the catalogue and course record keep the Chinese display title. This course is the reference example for the per-lecture source layout: the `.tex`, `cover.jpg`, and `figures/` live under `content/courses/oauth2-oidc-keycloak/source/01_oauth2_oidc_keycloak/`, and the lecture item in `course.json` records `"tex": "source/01_oauth2_oidc_keycloak/oauth2_oidc_keycloak_zh.tex"`. Recompile from that directory with `xelatex oauth2_oidc_keycloak_zh.tex`.

## How To Be A Great Engineer In The AI Era

| Field | Value |
| --- | --- |
| Catalogue id | `how-to-be-a-great-engineer-in-the-ai-era` |
| Lectures | 1 |
| Pages | 20 |
| PDF | `docs/pdfs/how_to_be_a_great_engineer_in_the_ai_era_mitchell_hashimoto_zh.pdf` |
| Thumbnail | `docs/thumbnails/bace77167cf148cc.webp` |
| Source course record | `content/courses/how-to-be-a-great-engineer-in-the-ai-era/course.json` |
| Video | https://www.youtube.com/watch?v=qHrXR1KYVjg |

This is a separate talk, not a FastAPI lecture and not a paper. Ryan Peterman interviews Mitchell Hashimoto on The Peterman Pod. The cover records the publish date as 2026-12-14 and the length as 73 minutes 16 seconds (4396 seconds). The catalogue stores that length as 73 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title.

## Software factories interview with Lauren Tan

| Field | Value |
| --- | --- |
| Catalogue id | `software-factories-lauren-tan` |
| Lectures | 1 |
| Pages | 20 |
| PDF | `docs/pdfs/software_factories_lauren_tan_zh.pdf` |
| Thumbnail | `docs/thumbnails/a5604551fd0df5a5.webp` |
| Source course record | `content/courses/software-factories-lauren-tan/course.json` |
| Video | https://www.youtube.com/watch?v=7_kbBlaCQ9k |

This is a separate talk from Lauren Tan’s “All Code Is Slop” notes. The YouTube channel is Matt Palmer; the guest is Lauren Tan. The cover records the publish date as 2026-12-11 and the length as about 92 minutes 41 seconds. The catalogue stores that length as 92 minutes and the term as 2026. The PDF filename is English; the catalogue and course record keep the Chinese display title.

## Software Fundamentals in the Age of AI

| Field | Value |
| --- | --- |
| Catalogue id | `software-fundamentals-in-the-age-of-ai` |
| Lectures | 1 |
| Pages | 12 |
| PDF | `docs/pdfs/software_fundamentals_in_the_age_of_ai_uncle_bob_zh.pdf` |
| Thumbnail | `docs/thumbnails/332a81cdf34cb0d8.webp` |
| Source course record | `content/courses/software-fundamentals-in-the-age-of-ai/course.json` |
| Video | https://www.youtube.com/watch?v=zcLPGC-tvgk |

This is a separate talk, like “All Code Is Slop”. Matt Pocock hosts the live conversation with Robert C. Martin (Uncle Bob). The cover records the YouTube publish date as 2026-12-12 and the length as about 56 minutes 39 seconds (3399 seconds). The catalogue stores that length as 56 minutes and the term as 2026. The PDF filename is English; the catalogue and course record keep the Chinese display title.

## Poteto / Syntax interview

| Field | Value |
| --- | --- |
| Catalogue id | `potetos-secret-to-quality-ai-code` |
| Lectures | 1 |
| Pages | 10 |
| PDF | `docs/pdfs/potetos_secret_to_quality_ai_code_zh.pdf` |
| Thumbnail | `docs/thumbnails/7acf1a28a9a04250.webp` |
| Source course record | `content/courses/potetos-secret-to-quality-ai-code/course.json` |
| Video | https://www.youtube.com/watch?v=oUxt3qG3QvE |

This is a separate talk, not a FastAPI lecture and not a paper. The Syntax channel hosts are Scott Tolinski and CJ Reynolds; the guest is Lauren Tan / Poteto. The cover records the video length as 28 minutes 46 seconds and the publish date as 2026-12-16. The catalogue stores that length as 28 minutes and the term as 2026. The PDF filename is English; the catalogue and course record keep the Chinese display title from the notes cover.

## Making Systems Programming Accessible

| Field | Value |
| --- | --- |
| Catalogue id | `making-systems-programming-accessible` |
| Lectures | 1 |
| Pages | 23 |
| PDF | `docs/pdfs/making_systems_programming_accessible_andrew_kelley_zh.pdf` |
| Thumbnail | `docs/thumbnails/5e1d5ba7aaebe0ed.webp` |
| Source course record | `content/courses/making-systems-programming-accessible/course.json` |
| Video | https://www.youtube.com/watch?v=Qncdi-Fg0-I |

This is a separate talk, not a FastAPI lecture and not a paper. The speaker is Andrew Kelley of the Zig Software Foundation; the YouTube channel is TigerBeetle, and the event is Systems Distributed in Cape Town. The cover records the video length as 47 minutes 46 seconds and the publish date as 2023-04-07. The catalogue stores that length as 47 minutes and the term as 2023. The PDF filename is English; the catalogue and course record keep the Chinese display title.

## Matt Pocock 21,000-line feature walkthrough

| Field | Value |
| --- | --- |
| Catalogue id | `ship-21k-line-feature-mattpocock-skills` |
| Lectures | 1 |
| Pages | 32 |
| PDF | `docs/pdfs/ship_21k_line_feature_mattpocock_skills_zh.pdf` |
| Thumbnail | `docs/thumbnails/44e37a54cd16469e.webp` |
| Source course record | `content/courses/ship-21k-line-feature-mattpocock-skills/course.json` |
| Video | https://youtu.be/jVBlkOF8sHk |

This is a separate talk, not a FastAPI lecture and not a paper. The YouTube video was published on 2026-11-18. The PDF cover records the length as 1 hour 9 minutes 30 seconds (4170 seconds). The catalogue stores that length as 70 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title from the first page.

## Rust is NOT hard to learn

| Field | Value |
| --- | --- |
| Catalogue id | `rust-is-not-hard-to-learn` |
| Lectures | 1 |
| Pages | 26 |
| PDF | `docs/pdfs/rust_is_not_hard_to_learn_francesco_ciulla_zh.pdf` |
| Thumbnail | `docs/thumbnails/70f9afc7aac4e9f5.webp` |
| Source course record | `content/courses/rust-is-not-hard-to-learn/course.json` |
| Video | https://www.youtube.com/watch?v=5JIc5av34hI |

This is a separate talk, not a FastAPI lecture and not a paper. The speaker is Francesco Ciulla; the channel is Rust Nation UK. The video length is 42 minutes 37 seconds (2557 seconds). The catalogue stores that length as 43 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title.

## Poteto on shipping thousands of PRs at SpaceX

| Field | Value |
| --- | --- |
| Catalogue id | `poteto-spacex-shipping-prs` |
| Lectures | 1 |
| Pages | 16 |
| PDF | `docs/pdfs/spacex_shipping_prs_poteto_zh.pdf` |
| Thumbnail | `docs/thumbnails/546f49406fe614c3.webp` |
| Source course record | `content/courses/poteto-spacex-shipping-prs/course.json` |
| Video | https://www.youtube.com/watch?v=MN9dGgmLyso |

This is a separate talk from the Syntax / Poteto interview already in the catalogue. The guest is Poteto, creator of pstack; the YouTube channel is Matt Pocock. The cover records the publish date as 2026-10-03 and the length as 1:05:36 (3936 seconds). The catalogue stores `duration_minutes: 65` and `term: 2026`. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title `SpaceX 月均千级 PR 工程实践 — Poteto`.

## TanStack Router Course

| Field | Value |
| --- | --- |
| Catalogue id | `tanstack-router-course` |
| Lectures | 1 |
| Pages | 33 |
| PDF | `docs/pdfs/tanstack_router_course_zh.pdf` |
| Thumbnail | `docs/thumbnails/2c2a461c0e974efe.webp` |
| Source course record | `content/courses/tanstack-router-course/course.json` |
| Lecture source | `content/courses/tanstack-router-course/source/01_tanstack_router_course/tanstack_router_course_zh.tex` |
| Video | https://www.youtube.com/watch?v=P-UIf7V7gV0 |

This is a separate course, not a FastAPI lecture and not a paper. The YouTube channel is freeCodeCamp.org; the course lecturer is Tapas Adhikary of tapaScript. The cover records the publish date as 2026-10-08 and the length as 1 hour 32 minutes 23 seconds (5543 seconds). The catalogue stores that length as 92 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title `TanStack Router 课程：Loader、认证与类型安全路由`. The `.tex`, `cover.jpg`, and `figures/` live under `content/courses/tanstack-router-course/source/01_tanstack_router_course/`, and the lecture item in `course.json` records `"tex": "source/01_tanstack_router_course/tanstack_router_course_zh.tex"`. Recompile from that directory with `xelatex tanstack_router_course_zh.tex`.

## Jascha Sohl-Dickstein at the 2026 Conference on Physics and AI

| Field | Value |
| --- | --- |
| Catalogue id | `jascha-sohl-dickstein-physics-ai-2026` |
| Lectures | 1 |
| Pages | 23 |
| PDF | `docs/pdfs/jascha_sohl_dickstein_physics_ai_2026_zh.pdf` |
| Thumbnail | `docs/thumbnails/4f0461f4fcbbb06b.webp` |
| Source course record | `content/courses/jascha-sohl-dickstein-physics-ai-2026/course.json` |
| Lecture source | `content/courses/jascha-sohl-dickstein-physics-ai-2026/source/01_jascha_sohl_dickstein_physics_ai_2026/jascha_sohl_dickstein_physics_ai_2026_zh.tex` |
| Video | https://youtu.be/3LZN2UUxDos |

This is a separate talk, not a FastAPI lecture and not a paper. The speaker is Jascha Sohl-Dickstein of Anthropic; the YouTube channel is Stanford HAI. The cover records the publish date as 2026-06-30 and the length as 45:14 (2714 seconds). The catalogue stores that length as 45 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title from the first page. The `.tex`, `cover.jpg`, and `figures/` live under `content/courses/jascha-sohl-dickstein-physics-ai-2026/source/01_jascha_sohl_dickstein_physics_ai_2026/`, and the lecture item in `course.json` records `"tex": "source/01_jascha_sohl_dickstein_physics_ai_2026/jascha_sohl_dickstein_physics_ai_2026_zh.tex"`. Recompile from that directory with `xelatex jascha_sohl_dickstein_physics_ai_2026_zh.tex`.

## Infrastructure As Code

| Field | Value |
| --- | --- |
| Catalogue id | `infrastructure-as-code` |
| Lectures | 4 |
| Pages | 102 |
| PDFs | `docs/pdfs/infrastructure_as_code_01_cloud_init_tailscale_zh.pdf` through `infrastructure_as_code_04_jellyfin_vps_caddy_tailscale_zh.pdf` |
| Source course record | `content/courses/infrastructure-as-code/course.json` |
| Lecture sources | `content/courses/infrastructure-as-code/source/01_cloud_init_tailscale/` through `04_jellyfin_vps_caddy_tailscale/` |
| Playlist | https://www.youtube.com/playlist?list=PLbKN2w7aG8EIbpIcZ2iGGsFTIZ-zMqLOn |

This is a separate course from the FastAPI series. The YouTube channel is Tailscale; the speaker is Alex. Lectures are listed in series order, Part 1 through Part 4, even though the playlist currently shows newest first. The four videos were published from 2024-08-02 to 2024-09-14. Lecture lengths in minutes are the video durations rounded to the nearest minute: 9, 15, 36, and 43. The catalogue stores `term: 2024`. The PDF filenames are English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display titles from the first page of each PDF. Each lecture has a recompilable source folder with the matching `.tex` stem, `cover.jpg`, and the `figures/` referenced by that `.tex`. The lecture items in `course.json` record the optional `"tex"` path. Recompile from a lecture directory with `xelatex` and the `.tex` filename, for example `xelatex infrastructure_as_code_01_cloud_init_tailscale_zh.tex`.


## Orca CEO on managing hundreds of AI agents

| Field | Value |
| --- | --- |
| Catalogue id | `orca-ceo-managing-hundreds-of-ai-agents` |
| Lectures | 1 |
| Pages | 18 |
| PDF | `docs/pdfs/orca_ceo_managing_hundreds_of_ai_agents_zh.pdf` |
| Thumbnail | `docs/thumbnails/98b3f4c4e9c9f167.webp` |
| Source course record | `content/courses/orca-ceo-managing-hundreds-of-ai-agents/course.json` |
| Lecture source | `content/courses/orca-ceo-managing-hundreds-of-ai-agents/source/01_orca_ceo_managing_hundreds_of_ai_agents/orca_ceo_managing_hundreds_of_ai_agents_zh.tex` |
| Video | https://youtu.be/LZlbXApG60E |

This is a separate talk, not a FastAPI lecture and not a paper. The guest is 梁津晶 (Jinjing Liang), Orca CEO and founder; the YouTube channel is 课代表立正. The cover records the publish date as 2026-09-18 and the length as 01:06:53 (4013 seconds). The catalogue stores that length as 67 minutes and the term as 2026. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title from the first page. The `.tex`, `cover.jpg`, and `figures/fig_01_interview_roadmap.jpg` live under `content/courses/orca-ceo-managing-hundreds-of-ai-agents/source/01_orca_ceo_managing_hundreds_of_ai_agents/`, and the lecture item in `course.json` records `"tex": "source/01_orca_ceo_managing_hundreds_of_ai_agents/orca_ceo_managing_hundreds_of_ai_agents_zh.tex"`. Recompile from that directory with `xelatex orca_ceo_managing_hundreds_of_ai_agents_zh.tex`.


## AI Coding for Real Engineers

| Field | Value |
| --- | --- |
| Catalogue id | `ai-coding-for-real-engineers` |
| Lectures | 2 |
| Pages | 53 |
| PDFs | `docs/pdfs/ai_coding_for_real_engineers_01_cheatsheet_zh.pdf`, `docs/pdfs/ai_coding_for_real_engineers_02_detailed_guide_zh.pdf` |
| Thumbnails | `docs/thumbnails/202de4627ec8cee9.webp`, `docs/thumbnails/c9c09387410ec9c1.webp` |
| Source course record | `content/courses/ai-coding-for-real-engineers/course.json` |
| Lecture sources | `content/courses/ai-coding-for-real-engineers/source/01_cheatsheet/ai_coding_for_real_engineers_01_cheatsheet_zh.tex`, `content/courses/ai-coding-for-real-engineers/source/02_detailed_guide/ai_coding_for_real_engineers_02_detailed_guide_zh.tex` |
| Course | https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-m0k0w |

These are Chinese study notes for Matt Pocock’s AI Hero course *AI Coding for Real Engineers*, not a YouTube lecture and not a paper. The first PDF is the 13-page cheatsheet; the second is the 40-page detailed reference and study guide. Both covers record the compile date as 2026-12-20. The notes cite [mattpocock/skills](https://github.com/mattpocock/skills), [AI Skills for Real Engineers](https://www.aihero.dev/skills), and [Sandcastle](https://github.com/mattpocock/sandcastle). The catalogue stores `term: 2026`. These written guides have no video length, so `duration_minutes` is 0 and the item meta omits minutes. The PDF filenames are English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display titles from the first pages. Each lecture folder is self-contained: the `.tex` file and its `\input{preamble-extra.tex}` live together, with no cover image or `figures/` because the notes draw diagrams inline with TikZ. Recompile from the lecture directory with `xelatex` and the matching `.tex` filename.

## Lauren Tan Agents Masterclass livestream

| Field | Value |
| --- | --- |
| Catalogue id | `lauren-tan-agents-masterclass` |
| Lectures | 1 |
| Pages | 35 |
| PDF | `docs/pdfs/lauren_tan_agents_masterclass_zh.pdf` |
| Thumbnail | `docs/thumbnails/9fbe3405104e5d90.webp` |
| Source course record | `content/courses/lauren-tan-agents-masterclass/course.json` |
| Lecture source | `content/courses/lauren-tan-agents-masterclass/source/01_lauren_tan_agents_masterclass/lauren_tan_agents_masterclass_zh.tex` |
| Video | https://x.com/0xMortyx/status/2133607494563893559 |

This is a separate talk from Lauren Tan’s other notes already in the catalogue. The speaker is Lauren Tan (@poteto). The source is an X post by Morty (@0xMortyx) that shares her Agents Masterclass livestream on running AI agents / Grok Bots without burning credits. The cover records the publish date as 2026-12-17 and the recording length as 5 hours 24 minutes, with the effective lecture ending at 04:24:20. The catalogue stores `duration_minutes: 324` and `term: 2026`. The PDF filename is English; `_zh` marks the Chinese notes. The catalogue and course record keep the Chinese display title `高效运行 AI Agents 而不烧光额度 — Lauren Tan`. The `.tex`, `cover.jpg`, and `figures/` live under `content/courses/lauren-tan-agents-masterclass/source/01_lauren_tan_agents_masterclass/`, and the lecture item in `course.json` records `"tex": "source/01_lauren_tan_agents_masterclass/lauren_tan_agents_masterclass_zh.tex"`. Recompile from that directory with `xelatex lauren_tan_agents_masterclass_zh.tex`.

## Stanford CS329Z: Engineering AI Agents

| Field | Value |
| --- | --- |
| Catalogue id | `stanford-cs329z` |
| Lectures | 19 |
| Pages | 1018 |
| PDFs | `docs/pdfs/01-cs329z-what-are-agentic-systems.pdf` through `docs/pdfs/19-cs329z-proactive-agents.pdf` |
| Source course record | `content/courses/stanford-cs329z/course.json` |
| Lecture sources | `content/courses/stanford-cs329z/source/01_cs329z_what_are_agentic_systems/01-cs329z-what-are-agentic-systems.tex` through `source/19_cs329z_proactive_agents/19-cs329z-proactive-agents.tex` |
| Course homepage | https://cs329z.stanford.edu/ |
| Playlist | https://youtube.com/playlist?list=PLPRcF5HR02_U |

This is the Autumn 2026 Stanford course taught by Diyi Yang, Michael Ryan, and John Yang. The YouTube playlist has 18 videos; Session 16 (SWE-bench) is linked from the course homepage. Lecture lengths in minutes are the cover durations rounded to the nearest minute. The catalogue stores `term: Autumn 2026`. The PDF filenames are the English lecture slugs. The catalogue and course record keep the Chinese display titles from each notes cover. Each lecture item in `course.json` records a `"tex"` path. Recompile a lecture from its source directory, for example `xelatex 01-cs329z-what-are-agentic-systems.tex`.

## Lecture source files

Published PDFs stay in `docs/pdfs/`. Recompilable notes sources, when available, live beside the course record and stay out of `docs/`, so GitHub Pages continues to serve only the reader, catalogue, PDFs, and thumbnails. The same relative `.tex` and figure paths can later feed a Next.js static web version.

Use one self-contained directory per lecture, including single-lecture courses, so `cover.jpg` and `figures/` never collide:

```text
content/courses/<course-id>/
  course.json
  source/
    01_<lecture-slug>/
      <stem>.tex
      cover.jpg
      figures/
    02_<lecture-slug>/
      ...
```

Rules for each lecture folder:

- Name the `.tex` file with the same English lowercase stem as the PDF in `docs/pdfs/`.
- Keep `cover.jpg` only when the notes use that cover.
- Put in `figures/` only the `.jpg` or `.png` images that `\includegraphics` actually references. `xelatex` does not natively read `.webp`; a later web build can optimize those images to WebP.
- Use relative image paths only. Do not store private or local absolute paths.
- Fix `\notedate` to a calendar date. Do not use `\today`.
- Do not commit unreferenced frames, raw video or audio, `frames/`, `contact/`, or LaTeX build artifacts.

On the matching lecture item in `content/courses/<course-id>/course.json`, the optional `"tex"` field points at that source, relative to the course directory, for example `"tex": "source/01_<slug>/<stem>.tex"`. Older courses may omit `"tex"`. `docs/data/catalog.json` and the reader do not require this field.

The OAuth 2 and OIDC Keycloak notes are the reference example.

## Adding a course

1. Create `content/courses/<course-id>/course.json`. Use the FastAPI course record as the field list: `id`, `title`, `institution`, `term`, `description`, `tags`, `source_url`, `featured`, and `items`.
2. Each item needs `file`, `title`, `order`, `expected_pages`, `duration_minutes`, `instructor`, `source_url`, `source_label`, and `meta`. `file` is the PDF filename only. When lecture sources are included, also set the optional `"tex"` field as described above.
3. Copy the PDF into `docs/pdfs/` without rewriting it. Record the byte size and SHA-256. If sources are included, place them under `content/courses/<course-id>/source/<nn>_<lecture-slug>/`, not under `docs/`.
4. Add a WebP thumbnail at `docs/thumbnails/<sha256-prefix>.webp` when the catalogue item has a `thumbnail`.
5. Add the course object and one item per lecture to `docs/data/catalog.json` (`schema_version` 1). A lecture item uses `kind: "lecture"`, plus `id`, `course_id`, `title`, `order`, `pages`, `bytes`, `sha256`, `pdf` (path relative to `docs/`, such as `pdfs/name.pdf`), `thumbnail`, `instructor`, `source_url`, `source_label`, and `meta`.
6. Point the course’s `item_ids` at those item ids, in lecture order. Update `item_count`, `lecture_count`, `page_count`, and the top-level `stats` (`course_count`, `lecture_count`, `page_count`, `paper_count`, `pdf_bytes`).
7. Keep the new PDF out of the GPL. Keep the instructor and source URL on both the course record and the catalogue item.

The reader opens a lecture at `reader.html?id=<item id>`.

## Adding an article

PDF lectures in this import do not include a web article. To add a reflowable article later, set the catalogue item’s `web` object to `article`, `document`, and `sha256`. `article` is the HTML path, `document` is the chapter JSON path, and `sha256` is the SHA-256 of the article HTML. The reader checks that hash before displaying the article. Put those files under `docs/` and keep their paths relative.

## Adding a paper

`docs/data/catalog.json` has `"papers": []`, so the papers page reports that none are listed. To list one, append an object with `title`, `meta`, `url`, and an optional `icon`. `url` is a relative path such as `papers/<name>__paper.html`. Place the article under `docs/papers/`. The papers page reads only the `papers` array.

The 提交 PDF page still links to the lecture-to-notes contribution guide. Material for this site is added in this repository with the steps above.

## Leave out

Do not add video, caches, virtual environments, credentials, private filesystem paths, unreferenced frames, or LaTeX build artifacts. Lecture `.tex` sources and the `.jpg` / `.png` figures they reference belong under `content/courses/<course-id>/source/`, not under `docs/`. Do not replace unrelated files already in the repository when importing another course.
