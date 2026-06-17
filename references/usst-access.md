# USST Access Map

Use this map when a paper is not available by open HTTP download and the user needs to rely on Shanghai University of Technology access.

## Official Entry Points

- USST library homepage: https://library.usst.edu.cn/
- Database navigation: https://library.usst.edu.cn/sjkzy/list.htm
- Literature delivery: https://library.usst.edu.cn/1446/list.htm
- University VPN / campus access portal: use the current official USST login path in the browser session.

## Recommended Route

1. Start from an exact DOI, PMID, PMCID, or article title.
2. Search the USST library or database portal first.
3. Open the article landing page or full-text page inside the user's logged-in Chrome session.
4. Save the PDF with `scripts/browser_pdf_downloader.mjs` when the browser can already display the file.
5. If the page asks for login, CAPTCHA, or re-authentication, stop and ask the user to finish it in Chrome.

## Fallbacks

- Use `library-needed` when the paper looks subscription-gated.
- Use literature delivery or interlibrary loan when the user has legitimate access but the publisher will not expose a direct PDF.
- Use `metadata_only` when only a record or abstract is available.

## Notes

- Do not assume ZJU-specific discovery URLs or selectors.
- Adapt the page selectors, database names, and login flow to the current USST site the user is actually using.
- Keep the browser context user-owned and user-authenticated only.
