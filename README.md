# GA4 Weekly Report for n8n

An n8n workflow that pulls last week's traffic (Monday to Sunday) from Google Analytics 4 every Monday at 10 AM and adds it to a Google Sheet.

It has six steps and needs no paid tools or AI.

## What you get

One row per day, traffic source and page, with these columns:

| Column | What it shows |
|---|---|
| `date` | The day, such as 28 Dec 2026 |
| `sessionSourceMedium` | Where the visit came from, such as google / organic |
| `pageLocation` | The page address |
| `totalUsers` | Number of users |
| `sessions` | Number of sessions |
| `engagedSessions` | Number of engaged sessions |

## Before you start

You'll need:

- n8n, either [n8n Cloud](https://n8n.io) or installed on your own computer
- A Google account that can view your GA4 property
- A Google Sheet you can edit

If you run n8n yourself, you'll also need a Google Cloud project with these APIs switched on: **Google Analytics Data API**, **Google Sheets API** and **Google Drive API**.

## How to use it

1. Download `ga4-weekly-report-n8n.json` from this page.
2. In n8n, create a new workflow, open the three-dot menu and choose **Import from file**.
3. Open **Get GA4 report**, connect your Google account and replace `YOUR_GA4_PROPERTY_ID` with your own. It's the number in GA4 under **Admin > Property details**, not the ID that starts with G-.
4. Open **Keep live site only** and replace `www.example.com` with your website.
5. In your Google Sheet, add these headers in row 1, one per column:

   `date`, `sessionSourceMedium`, `pageLocation`, `totalUsers`, `sessions`, `engagedSessions`

6. Open **Add to Google Sheet**, connect your Google account and paste your sheet's link. Change `Sheet1` if your tab has another name.
7. Click **Execute** to test it, then check your sheet.
8. Publish or activate the workflow so it runs every week.

## How it works

1. **Every Monday 10 AM** starts the workflow.
2. **Get GA4 report** fetches the last complete week, Monday to Sunday, so no day is counted in two reports.
3. **Keep live site only** drops staging and test pages.
4. **Sort by date** puts the oldest day first.
5. **Make date readable** turns 20261228 into 28 Dec 2026.
6. **Add to Google Sheet** adds the rows below last week's.

## If something goes wrong

- **GA4 returns an empty result:** check you're using **Session source / medium**, not **Source / medium**. The second one only covers visits linked to a key event, so it can come back almost empty.
- **"Forbidden" error in Google Sheets:** share the sheet with the Google account you connected, as an Editor.
- **"Access blocked" when you sign in:** add your Google account as a test user in your Google Cloud project.
- **No rows after the filter:** make sure the condition is **contains**, not **is equal to**.

## Good to know

- Don't add up the `totalUsers` column to get your total users. One person can appear in several rows, because the data is split by day, source and page. Use the rows to compare pages and sources.
- The timezone is set to Asia/Kolkata. Change it in the workflow's **Settings**.
- Each run adds new rows, so clear your test rows before the first real run.
- If n8n runs on your own computer, the computer has to be on and awake at that time.
- Never share your Client ID, Client Secret or an exported workflow without checking it for private details first.

Found a problem or have an idea? Open an issue on this page.
