# Stage 1 Package: NSE Validation Kit

This package contains what Stage 1 could verify, and the one test I could not run from here.

## What is inside

| Path | What it is for |
|---|---|
| `REPORT_STAGE1.md` | Full Stage 1 report: inspection, test results, defects, limits, next steps |
| `validation/` | Harness that runs the existing project's real NSE parsing code against sample files |
| `validation/results/run.log` | Output from the last full validation run (34 passed, 0 failed) |
| `scripts/nse_probe.py` | Downloads the NSE reports the app uses and checks them |
| `.github/workflows/nse-live-probe.yml` | Runs the probe on GitHub's servers, on demand |

## Step 1: Run the live NSE test on GitHub (no coding needed)

This is the test that tells us whether NSE's files can be downloaded and read. I could not run it from my environment.

1. Open your GitHub repository in a web browser.
2. Click **Add file** → **Upload files**, then drag the `scripts` folder and the `.github` folder from this package into the repository's top level. Keep the folder structure exactly as it is. If the `.github` folder does not upload (macOS sometimes hides it), create the file manually: **Add file** → **Create new file**, type `.github/workflows/nse-live-probe.yml` as the name, and paste in the contents.
3. Click **Commit changes**. This only adds two new files. It does not change any existing file.
4. Click the **Actions** tab, then **NSE Live Probe** on the left, then **Run workflow**.
5. Optional: type trading dates in the box (for example `2026-11-25 2026-11-26`). Leave it empty to test the last five weekdays. Holidays will appear as "not found", which is expected.
6. Wait about 5 to 10 minutes, then open the finished run. The **Summary** page shows a table of each report, whether it downloaded, and whether the file checked out.
7. Share the summary table with me, or copy it into the chat.

Each run also saves the downloaded files as a downloadable **Artifact** at the bottom of the run page, for 30 days.

## Important notes

- The probe only reads NSE's public archive files. It does not log in and does not change your app.
- If every row says "Failed", NSE may be blocking GitHub's servers. That is an important result too, and it changes the design of the downloader.
- NSE's website terms of use govern automated downloading. Please check them before running the probe frequently.
- This is research support, not financial advice.
