# Duke iGEM Wet Lab Tracker — public demo

A single self-contained `index.html`. Everything a visitor enters is saved in their own
browser (localStorage) under the key `duke-igem-demo-v1`. No server, no database, no
accounts, and nothing is sent anywhere. Each visitor gets their own private copy of the
sample data.

## Deploy

Any static host works. The folder only needs `index.html`.

**Netlify Drop** (fastest, no account needed to start)
1. Go to https://app.netlify.com/drop
2. Drag this folder onto the page.
3. You get a live URL straight away. Claim it with an account to keep it and rename it.

**Vercel**
1. Sign in at https://vercel.com and choose "Add New… → Project".
2. Either drag the folder in, or push it to a GitHub repo and import that repo.
3. Framework preset: "Other". No build command, no output directory.
4. Deploy. The URL looks like `duke-igem-demo.vercel.app`, changeable in project settings.

**GitHub Pages**
1. Put `index.html` at the root of a public repository.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/` after a minute or two.

## Internet connection

The page loads one library from a CDN (jsPDF, for the PDF export). Everything else is
inline. If that CDN is unreachable the tracker still works and only the export shows an
error message.

## Editing the demo

- **Sample data** is in the `seed()` function near the bottom of the script. Projects,
  experiments and docs are plain objects; days are relative to the day the visitor opens
  the page (`d:-12` is twelve days ago, `d:3` is three days ahead), so the calendar always
  looks current.
- **Changing the sample data** after people have already visited: bump `KEY` (e.g. to
  `duke-igem-demo-v2`), otherwise returning visitors keep the old copy saved in their
  browser.
- **Colors** are in `PALETTE`, and the Duke blues are the first two entries.

## Difference from the team tracker

This demo is a copy of the private team tracker with the storage layer swapped out. The
team version saves to shared storage on claude.ai so that everyone sees the same data;
this one saves to the visitor's own browser. The interface, the PDF export and the rest of
the behaviour are the same.
