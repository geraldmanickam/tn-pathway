# TN Pathway – Tamil Nadu Higher Education Guide 2025

A free, bilingual (Tamil + English) college admission guidance website for Tamil Nadu HSC (+2) students and their parents.

## What it does
- Search colleges by marks, category (OC/BC/MBC/SC/ST), district, hostel, govt/private
- Eligibility check with visual cutoff bar
- Course guide for Engineering, MBBS, Arts & Science, Commerce, Pharmacy, Law, B.Ed, Polytechnic
- Application deadlines with official portal links
- Built-in chatbot (Vazhikatti) answering common admission questions
- Fully bilingual: switch between Tamil and English instantly

## Files
```
index.html          ← the entire website (single file)
data/
  colleges.json     ← all college records with cutoffs, fees, hostel info
  courses.json      ← stream guide with eligibility, govt job paths
  deadlines.json    ← application dates and portals
README.md           ← this file
```

## How to deploy to GitHub Pages (free hosting)

1. Go to https://github.com and create a free account
2. Click "New repository" → name it `tn-pathway` → set to **Public** → click Create
3. Upload all files: click "Add file" → "Upload files" → drag all files including the `data/` folder
4. Commit the files
5. Go to **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)** → Save
6. Wait 2 minutes → your site is live at: `https://YOUR_USERNAME.github.io/tn-pathway`
7. Share that link on WhatsApp — it shows a preview and opens in any browser!

## How to update data
- Open `data/colleges.json` in any text editor (Notepad, VS Code)
- Edit fees, cutoffs, seats, or add new colleges following the same JSON format
- Save and re-upload to GitHub → site updates automatically

## Data sources
- TNEA cutoffs: https://www.tnea.ac.in
- NEET TN counselling: https://www.tnmedicalselection.net
- Arts & Science admission: https://www.tnahei.in
- TN Higher Education Dept: https://higher.tn.gov.in
- Polytechnic: https://www.tnpolytechnicdmissions.ac.in
- Law colleges: https://www.tndalu.ac.in
- B.Ed: https://www.tnteu.ac.in

## Disclaimer
Cutoff marks shown are historical estimates based on previous years. Always verify at official portals before applying. This website is for guidance only.

## License
Free for all students. No login required.
