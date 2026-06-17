# usst-literature-downloader

Codex skill for legally searching, downloading, verifying, and organizing academic literature through Shanghai University of Technology (USST) library/VPN/database access or an already logged-in Chrome session.

中文简介：这是一个面向上海理工大学图书馆、VPN/WebVPN、数据库导航和已登录浏览器会话的文献下载与整理 skill。它整合开放全文下载、候选文献表、中文报告、PDF 验证，以及“网页里能打开 PDF 但命令行 403/401”的浏览器会话保存流程。

## What It Does

- Plans searches from DOI, title, PMID, PMCID, or topic.
- Downloads directly accessible lawful PDF/HTML/XML files.
- Uses a user-authenticated Chrome session for institutionally available PDFs.
- Verifies PDF signatures and extracts text for readability checks.
- Produces Chinese reports, download logs, candidate tables, and clean output folders.

## Boundaries

This skill only uses user-authorized access. It does not bypass paywalls, DRM, CAPTCHA, Cloudflare, school login, publisher bot checks, two-factor authentication, or account restrictions. If a page asks for verification, the user must complete it in Chrome.

Avoid broad automated scraping, whole-issue downloads, or large unattended batches.

## Install

Clone this repository into your Codex skills directory:

```powershell
git clone https://github.com/<your-user>/usst-literature-downloader.git "$env:USERPROFILE\.codex\skills\usst-literature-downloader"
```

Restart Codex so the skill can be discovered.

## Usage

```text
Use $usst-literature-downloader 通过我已登录的上海理工大学图书馆/VPN 浏览器会话下载并整理这些 DOI 的 PDF 和补充材料，并生成 manifest。
```

For institutional browser downloads, Chrome must already be logged in by the user and a compatible CDP/web-access proxy must be available.

## Sources

This skill combines and adapts ideas/code from:

- [baihe26/zju-literature-downloader](https://github.com/baihe26/zju-literature-downloader)
- [Lucaswangzcx/literature-downloader-skill](https://github.com/Lucaswangzcx/literature-downloader-skill)

Both upstream projects are MIT licensed.
