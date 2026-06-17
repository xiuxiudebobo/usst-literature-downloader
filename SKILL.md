---
name: usst-literature-downloader
description: Use this skill when the user needs to search, legally download, verify, organize, or report academic papers through Shanghai University of Technology (USST) library, VPN/WebVPN, database navigation, publisher pages, or an already logged-in Chrome session; use it for DOI/title-based paper retrieval, open-access full text, institutional PDF downloads, supporting information, batch literature logs, candidate tables, or PDF text verification.
---

# USST Literature Downloader

## Overview

Use this skill to combine open-access harvesting with USST-authenticated browser downloads. Keep the workflow legal, small-batch, and auditable.

## Workflow

1. Decide the access route.
   - Use direct HTTP for open PDF, HTML, or XML.
   - Use the logged-in USST browser session when the file only opens inside the user's authenticated Chrome, VPN, or database page.
   - Stop when login, CAPTCHA, paywall, or security challenge appears.

2. Build the literature plan.
   - Use `scripts/litplan.py` for DOI, title, or topic planning.
   - Use `references/search-strategy.md` for query design and source selection.
   - Use `references/source-quality.md` when impact factor, JCR quartile, or indexing status matters.

3. Harvest lawful full text.
   - Use `scripts/prepare_harvest_run.py`, `scripts/rank_candidates.py`, and `scripts/download_accessible_fulltexts.py` for direct-access files.
   - Use `scripts/cdp_open_url.mjs` and `scripts/browser_pdf_downloader.mjs` for content that is only available inside the authenticated browser session.
   - Prefer exact DOI or article landing pages before trying broad searches.

4. Verify and organize.
   - Use `scripts/extract_pdf_text.py` to confirm the file is a readable PDF.
   - Use `scripts/generate_readable_report.py`, `scripts/make_student_outputs.py`, and `scripts/organize_final_outputs.py` to produce Chinese reports, logs, and clean output folders.
   - Keep filenames readable and keep a manifest for multi-paper runs.

## USST Access Map

Read `references/usst-access.md` before attempting an institutional-access download.
Use the official USST library homepage, database navigation, VPN/WebVPN, and literature delivery route before switching tactics.

## Guardrails

- Do not bypass paywalls, DRM, CAPTCHA, login pages, Cloudflare, or other access controls.
- Do not inspect cookies, passwords, local storage, or browser profiles.
- Do not mass download journals or volumes.
- Work in small batches and stop on security prompts.
- Record inaccessible items honestly as `library-needed`, `inaccessible`, or `metadata_only`.

## Resources

### scripts/
Use these helpers for repeatable download and verification work:
- `litplan.py`
- `prepare_harvest_run.py`
- `rank_candidates.py`
- `download_accessible_fulltexts.py`
- `generate_readable_report.py`
- `make_student_outputs.py`
- `organize_final_outputs.py`
- `cdp_open_url.mjs`
- `browser_pdf_downloader.mjs`
- `extract_pdf_text.py`

### references/
Read these when planning or reporting:
- `usst-access.md`
- `batch-harvest.md`
- `full-text-access.md`
- `organization.md`
- `output-reporting.md`
- `search-strategy.md`
- `source-quality.md`
- `prompt_template.md`

### assets/
No bundled assets are required.
