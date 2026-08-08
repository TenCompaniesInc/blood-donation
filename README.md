# Uganda Blood Link — Coursework 2 Submission

**Internet Technology and Web Design (1302 ST)**
Group 1 · Victoria University Kampala · Lecturer: Mrs. Najjemba Olivia Damalie

---

## What's in this folder

```
blood-donation-website/
├── index.html              # 1.0  Home
├── about.html              # 2.0  About Us
├── register.html           # 3.0  Register as Donor
├── login.html              # 4.0  Login
├── find-donor.html         # 5.0  Find Donor
├── emergency.html          # 6.0  Emergency Requests
├── donation-info.html      # 7.0  Blood Donation Information
├── news.html               # 8.0  News & Events
├── contact.html            # 9.0  Contact Us
├── dashboard.html          # 10.0 Admin Dashboard
├── profile.html            # 11.0 User Profile
├── privacy.html            # 12.0 Privacy Policy
├── faqs.html               # 13.0 Help / FAQs
├── documentation.html      # Bonus — CW1 revision (Content Inventory + IA Tree)
├── css/style.css           # All styling (design system, responsive, forms, tables)
├── images/                 # (empty — flag graphics come from Unicode)
├── Cover_Page.docx         # Ready-to-fill Word cover sheet for submission
└── README.md               # This file
```

## How the CW1 feedback was addressed

The **documentation.html** page (linked from the footer "Project Docs") includes:

1. **Revised Content Inventory** — now has 4 columns: Page, Content Items, **Content Themes** (the purpose/subject matter of each page), and **Content Formats** (text, image, form, button, video, icon, etc.)
2. **Tree Diagram Information Architecture** — visualized as a proper hierarchical tree with connector lines, not a flat list
3. **Hierarchical numbering system** — 0.0 root, 1.0 to 13.0 parent pages, X.Y for child pages
4. **Deeper items explicitly mapped** — User Profile (11.1–11.5), Emergency Requests (6.1–6.4), Admin Dashboard (10.1–10.8)

## How to run locally

Just open `index.html` in any browser — it's plain HTML/CSS, no server required.

```bash
# Or serve locally (optional):
python3 -m http.server 8000
# then open http://localhost:8000
```

## How to host it for FREE (10 marks)

Recommended: **InfinityFree** (infinityfree.net)

**Why we chose it:**
- Unlimited disk space
- Unlimited bandwidth
- Free subdomain (e.g. `ugandabloodlink.rf.gd`)
- Supports PHP + MySQL for future backend
- cPanel access with file manager and FTP
- No forced ads on your site

**Steps:**
1. Go to https://infinityfree.net and click **Sign Up**
2. Register with your email
3. Click **Create Account** → choose a subdomain (e.g. `ugandabloodlink.rf.gd`)
4. Once the account is created (5–10 minutes), open the **Control Panel**
5. Open **Online File Manager** (or use FTP with FileZilla using the credentials shown)
6. Navigate to the `htdocs` folder
7. **Delete** the default `index2.html` file
8. Upload **all files from this folder** (index.html, about.html, all other .html files, and the entire `css/` folder)
9. Visit your subdomain URL in a browser — the site is now live

**Backup option: GitHub Pages**
1. Create a new GitHub repo (e.g. `uganda-blood-link`)
2. Upload all files to the repo
3. Repo Settings → Pages → Deploy from branch `main`, folder `/`
4. Site goes live at `https://<your-username>.github.io/uganda-blood-link/`

## Submission steps (per CW2 instructions)

1. Open `Cover_Page.docx`
2. **Insert your university logo** at the top (replace the `[VICTORIA UNIVERSITY KAMPALA — LOGO]` placeholder)
3. **Fill in the submission date**
4. Take **screenshots of each page** on the live hosted site (Windows: Win+Shift+S, macOS: Cmd+Shift+4)
5. Paste each screenshot into the Word document with a caption naming the page
6. Save the Word doc and upload it to **v-class**
7. **Each of the 12 group members uploads the same document individually** on v-class (as required by CW2 instructions)
8. Prepare individual presentations for class (20 marks each)

## Marks breakdown

| Deliverable | Marks | Status |
|---|---|---|
| Functional website in HTML/CSS following W3C standards | 20 | ✅ 14 pages, semantic HTML, consistent nav |
| Free webhosting choice + deployment | 10 | ✅ InfinityFree recommended, instructions above |
| Individual class presentation | 20 | 📢 Practice individually |
| **Total** | **50** | |

## Technical notes

- Pure HTML5 + CSS3, no JavaScript framework
- Google Fonts (Inter + Poppins) loaded from CDN
- Fully responsive (desktop, tablet, mobile) using CSS Grid + Flexbox
- Semantic HTML: proper use of `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- All forms are functional (client-side alerts on submit — backend integration is the next phase)
- Interactive FAQ using native `<details>` / `<summary>` elements
- Emergency banner and consistent navigation across all 14 pages
- Design system based on CSS custom properties (variables) for easy theme changes

---

**Contact:** For any questions about this submission, message Mwesigwa Japheth (VU-BBC-2511-1177-DAY).
