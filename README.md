# GTSD Asset & CI Baseline Explorer

A static, read-only GitHub Pages web app for reviewing an Excel baseline locally in the browser.

## Publish to GitHub Pages
1. Create a **private** repository (subject to your organization's GitHub policy) or use an approved existing repository.
2. Upload `index.html` to the repository root. Do **not** upload any real asset/vulnerability workbook.
3. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save. GitHub Pages availability and access control depend on your organization/repository plan. Public Pages URLs are accessible to anyone who has the URL.
4. Open the published site in a current Edge or Chrome browser.
5. Click **Upload Excel .xlsx**, choose the provided template, then browse Overview, Assets, Dependencies, Vulnerabilities, Gaps, CMDB readiness, and Lists.

## Excel contract
Keep worksheet names and column headers unchanged: `Assets`, `Dependencies`, `Vulnerabilities`, `Gaps`, `CMDB_Readiness`, `Lists`. Each sheet uses headers in row 1. Use unique CI IDs and reference them consistently across sheets. Save as `.xlsx`.

## Security / limits
- The browser reads the selected file locally. This app does not transmit it, persist it, or edit the workbook.
- No SysAid, Lansweeper, GitHub API, or live CMDB integration is included.
- XLSX parser supports standard unencrypted ZIP/SpreadsheetML, shared strings and inline strings. It does not evaluate formulas, parse macros, or render embedded Excel charts. Maximum 20 MB; displays up to 1,000 matching table rows per view.
- Treat all included records as fictional illustrations. Validate the template and data classification with the CMDB programme and security teams before operational use.
