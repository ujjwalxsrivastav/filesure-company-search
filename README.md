# Company Search — FileSure AI Builder Project

A single-page company search app for Indian companies and LLPs: search by
name, CIN or LLPIN, filter by company type and status, and open any company
to see its incorporation details, registered office and annual compliance
checklist (AOC-4 / MGT-7 for companies, Form 8 / Form 11 for LLPs).

## Run it
Open `index.html` in any browser — no build step, no dependencies.
Deploy: drop the folder on GitHub Pages / Netlify / Vercel as-is.

## How it is built
- Plain HTML + CSS + vanilla JavaScript, one file.
- Search is instant (filters as you type), case-insensitive, matches name
  and CIN/LLPIN.
- Company detail opens in a native `<dialog>` with a compliance checklist
  that changes by entity type (LLP vs company).
- Data lives in a `COMPANIES` array in the script. In production this is
  replaced by an API call to MCA master data / a company-data provider —
  the UI does not change. Records in this demo are sample data (Klinixy LLP
  is the builder's own LLP).

## Why this problem
As a founder I incorporated an LLP and found company/compliance data
scattered across MCA pages. This is the lookup I wanted: one search box,
the facts that matter, and what filings are due each year.

## AI tools used
Built with AI assistance (Muse) — prompt log in `AI-CHATS.md`.
