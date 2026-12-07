# DCR मासिक संकलन — आकस्मात मृत्यू monthly register

A small web tool that takes the daily DCR Word files (`DCR__Dt.DD-MM-YYYY.docx`),
copies the **आकस्मात मृत्यूची सविस्तर माहिती** section, converts the Kruti Dev text to
Unicode Marathi (Nirmala UI font), and adds it to a month-wise Word file
`Akasmat_Mrutyu_YYYY-MM.docx`:

- one title and one continuous table per month
- days kept in date order, even if files are added out of order
- serial number (अ.क्र.) runs 1, 2, 3… through the month
- adding the same day again replaces that day (no duplicates)
- everything runs in the browser — no file is uploaded anywhere
- protected by a login ID and password: the tool's code is stored encrypted
  (AES-256-GCM, key derived with PBKDF2-SHA256, 250,000 rounds), so without the
  correct login the page cannot be opened or used, even by someone reading the code

## Daily use

1. Open the tool's link and log in. You stay logged in until you close the browser
   or press **Logout**.
2. Choose the day's DCR file (or several days at once) — or a whole month at once:
   **Choose a whole folder**, drop a folder, or choose a **.zip**. Only files named
   `DCR…docx` are used; PDFs, other reports and `~$` temp files are skipped.
3. Press **Add to monthly file**, then **Download Word file**.

The tool keeps a copy of the month in the same browser, so the next day you only add
the new DCR file. That copy is only a convenience — keep the downloaded Word file as
your real copy. To continue a month on another computer, choose the latest monthly
file in Step 1.

## Put it on GitHub Pages (one time)

1. Sign in at github.com and click **New repository**.
   Name it e.g. `dcr-akasmat-tool`. Choose **Private** or **Public** (see note), then **Create repository**.
2. On the new repository page click **uploading an existing file**, drag in
   `index.html`, `jszip.min.js` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose
   **Deploy from a branch**, branch **main**, folder **/(root)**, and click **Save**.
4. After a minute the page shows your link, like
   `https://<your-username>.github.io/dcr-akasmat-tool/`. Bookmark it.

Note: GitHub Pages from a private repository needs a paid GitHub plan. With a free
account the repository must be public — that only makes the tool's code public; the DCR
files you process never leave your computer and are never stored on GitHub.

## Files

- `index.html` — login page + the encrypted tool

The login ID and password are not written anywhere in this repository. To change
them, the page has to be rebuilt (encrypted again) with the new password.
- `jszip.min.js` — JSZip 3.10.1 (MIT), used to read and write .docx files
