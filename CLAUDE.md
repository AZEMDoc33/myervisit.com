# CLAUDE.md — Eric Cummins Website Reference Guide
> Drop this file into any new conversation and say: "Use this CLAUDE.md as your reference before making any changes to my websites."

---

## 🗂 SITE OVERVIEW

| Site | URL | GitHub Repo | Vercel Project ID |
|------|-----|-------------|-------------------|
| Main Physician Site | myervisit.com | AZEMDoc33/myervisit.com | prj_cHSm7Skhr9h6BoDC1xvNBKqydlbq |
| Staff Directory | directory.myervisit.com | AZEMDoc33/bgmc-directory | prj_bf7MewblLHm8NReFF40x177oCflS |
| Patient Portal | myervisit.com/portal | same repo as myervisit.com | same project |

**Vercel Team:** ericcummins33-4061s-projects
**Vercel Team ID:** team_KFSPAFbGtf3qi3lA1WzW96lS
**Node Version:** 24.x
**Deployment:** Auto-deploys on push to `main` branch in each repo

---

## 1. myervisit.com — Main Physician Site

### Tech Stack
- **Pure static HTML/CSS/JS** — no React, no Next.js, no build step
- 86% HTML, 13% CSS, 0.9% JS
- `styles.css` — global stylesheet (single file for entire site)
- `script.js` — global JS (mobile menu toggle, interactions)
- `vercel.json` — handles routing/redirects

### File Structure
```
/
├── index.html              ← Homepage
├── about.html              ← About Dr. Cummins
├── blog.html               ← Blog index page
├── contact.html            ← Contact page
├── resources.html          ← Free resources (PDFs)
├── team.html               ← Team page
├── add-to-home-screen.html ← PWA install instructions
├── inpatient-criteria-pdf.html ← Portal-related page
├── styles.css              ← ALL global styles
├── script.js               ← ALL global JS
├── vercel.json             ← Routing config
├── pt_thumbs_up.png        ← Local image asset
└── [blog-post-slug].html   ← Individual blog post files (flat at root)
```

### Blog Post Files (current)
- `five-subtle-signs-of-sepsis-you-shouldnt-ignore-.html`
- `six-simple-ways-we-build-trust-during-your-er-visit.html`
- `what-patients-really-remember-the-swedish-bus-crash-that-changed-how-i-think-about-healthcare.html`
- `your-ai-chatbot-isnt-a-doctor-it-just-plays-one-on-the-internet.html`

**Blog post URL pattern:** `myervisit.com/[slug]` (no .html extension in URL, handled by vercel.json)

### Navigation Structure
```
Logo: "Eric Cummins, MD / Anyone. Anything. Anytime."
Links: Home | About | Blog | Resources | Share Your Experience (#reviews)
Mobile: Hamburger menu → overlay with ✕ close button
```

### Page Sections (Index Page)
1. **Hero** — Large headline with italic emphasis word, subtext, 2 CTA buttons, professional photo, stat badge ("15+ Years")
2. **Features** — 3 cards: Blog, Resources, About (each with emoji icon, title, description, arrow link)
3. **Most-Read Posts** — 3 featured blog cards with category badge, read time, title, excerpt, "Read More →"
4. **Reviews / Share Your Experience** — Privacy note, links to external review platforms

### Content Assets (External CDN)
All PDFs and the main professional photo are hosted on Zyrosite CDN:
- **Photo:** `https://assets.zyrosite.com/cdn-cgi/image/format=auto,w=768,h=960,fit=crop/A3Q70Q8wK2taaqjP/cummins.professional.photo.8.14.2023-YZ9jy9WOVocq9xb6.jpg`
- **ER Visit Companion PDF:** `https://assets.zyrosite.com/A3Q70Q8wK2taaqjP/ed.visit.planner-A0xvxDB9kJUaa9oB.pdf`
- **Medication List PDF:** `https://assets.zyrosite.com/A3Q70Q8wK2taaqjP/simple-medication-log-sheet-planner-Yg242RrpxohG8BBl.pdf`
- **Medical History Form PDF:** `https://assets.zyrosite.com/A3Q70Q8wK2taaqjP/medical-history-planner-sheet-mp848RxRjeIjBKLe.pdf`

### Design Patterns to Preserve
- **Section labels:** Small caps/muted text label above h2 headings
- **Italic emphasis in headings:** Key words italicized for punch
- **Emoji icons:** Used for feature cards and About page focus areas (📝 📄 🩺 🏥 ⚡ 💬 🤝)
- **✦ symbol:** Used in credentials/bullet lists on About page
- **CTA buttons:** Primary + secondary button pairing in hero sections
- **Arrow links:** "Read More →" and "Learn More →" style inline links
- **Quote block:** Italicized pullquote with em-dash attribution
- **Footer layout:** Brand name + tagline + Quick Links column + Free Resources column + legal disclaimer

### Content Voice & Tone
- **Audience:** Patients and families, not clinicians
- **Tone:** Warm, conversational, honest, approachable — not clinical or academic
- **POV:** First person ("I've been an emergency medicine physician for over 15 years...")
- **Jargon:** Minimal; plain language preferred
- **Core tagline:** "Anyone. Anything. Anytime."

### About Page Key Facts
- **Name:** Dr. Eric Cummins, MD
- **Title:** Emergency Medicine Physician / Facility Medical Director
- **Hospital:** Banner Gateway Medical Center (BGMC)
- **Also:** Vice Chief of Staff, BGMC
- **Med school:** University of Arizona College of Medicine, Tucson
- **Residency:** The Ohio State University Wexner Medical Center
- **Experience:** 15+ years
- **Hometown:** Youngstown, Ohio

### Standard Footer Disclaimer
```
This website is for informational purposes only and does not constitute medical advice.
If you are experiencing a medical emergency, call 911 or go to your nearest emergency
department immediately.

© 2025 Eric Cummins, MD
```

---

## 2. directory.myervisit.com — BGMC Staff Directory

### Tech Stack
- **Single HTML file** — `index.html` only. All styling and functionality self-contained.

### Content Structure
- **Title:** "BGMC Phone Book"
- **Table columns:** Last Name | First Name | Phone | Specialty | Type
- **Audience:** BGMC ED staff (internal use only)

### Key Phone Numbers (Do Not Remove)
- BGMC Emergency Main Line: (480) 543-2485
- Charge RN: (480) 543-3333
- MRI Tech: (480) 543-5360
- Red Zone (RN): (480) 543-2349
- Triage (RN): (480) 543-5184
- Physician IT Hotline 24/7: (602) 747-7828

### Update Instructions
1. Maintain alphabetical order within each specialty group
2. Table format: `<tr><td>Last</td><td>First</td><td>Phone</td><td>Specialty</td><td>Type</td></tr>`
3. Cell = "Cell" for mobile numbers, "Office" for office lines
4. Specialty strings must match existing entries exactly (e.g., "Hematology/Oncology" not "Hem/Onc")

---

## 3. myervisit.com/portal — Patient Portal

- Sub-path of `myervisit.com` (same repo and Vercel project)
- Routing handled via `vercel.json`
- Related file: `inpatient-criteria-pdf.html`

---

## 🎨 DESIGN SYSTEM (myervisit.com)

### Fonts
```css
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;0,900;1,400;1,600&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&display=swap');
```
| Role | Font |
|------|------|
| Headings (h1–h4) | **Playfair Display**, Georgia, serif |
| Body / UI | **DM Sans**, sans-serif |

### Color Palette (CSS Variables)
```css
--navy:        #1E3A5F
--navy-light:  #2A4E7A
--gold:        #C9973A
--gold-light:  #E0B35A
--teal:        #3D7A8A
--teal-light:  #4E8E9E
--cream:       #F7F3EE
--cream-dark:  #EDE8E0
--charcoal:    #2D2D2D
--warm-white:  #FEFCF9
--muted:       #6B7280
```

### Shadows
```css
--shadow-sm:   0 2px 8px rgba(30,58,95,0.08)
--shadow-md:   0 6px 24px rgba(30,58,95,0.13)
--shadow-lg:   0 12px 48px rgba(30,58,95,0.18)
--shadow-gold: 0 4px 20px rgba(201,151,58,0.28)
```

### Spacing & Shape
```css
--radius:    12px
--radius-sm:  8px
--max-w:   1200px
--transition: 0.3s ease
```

### Responsive Breakpoints
| Breakpoint | Behavior |
|-----------|---------|
| ≤ 960px | 3-col grids → 2-col; hero stacks vertically |
| ≤ 600px | All grids → 1-col; hamburger menu shown |

---

## ⚙️ DEPLOYMENT WORKFLOW

```
Edit file → Commit & push to main branch → Vercel auto-deploys (~2 min)
```

---

## ✅ QUICK CHANGE CHECKLIST

- [ ] Which site/file is being modified?
- [ ] For new blog posts: create new .html at root, add to `blog.html` index
- [ ] For directory changes: edit `index.html` in bgmc-directory repo only
- [ ] Preserve all external CDN links (zyrosite.com assets)
- [ ] Keep footer disclaimer on all myervisit.com pages

---

---

# 📊 ED MONTHLY OPERATING REPORT (MOR) — FULL PIPELINE

> **One-sentence start prompt for a new month:**
> *"Here's [Month].xlsx — run the full MOR pipeline and push to the site."*

---

## 🔑 CREDENTIALS & IDs

| Item | Value |
|---|---|
| GitHub Repo | `AZEMDoc33/myervisit.com` |
| GitHub Token | `[GITHUB_TOKEN — store in Claude Project instructions, not in this file]` |
| Vercel Team ID | `team_KFSPAFbGtf3qi3lA1WzW96lS` |
| Vercel Project ID | `prj_cHSm7Skhr9h6BoDC1xvNBKqydlbq` |
| Live URL | `myervisit.com/ed-metrics` |
| MOR file path pattern | `ed-metrics/2026/[month].html` |
| Index hub file | `ed-metrics/index.html` |

---

## 📁 FILE STRUCTURE FOR ED METRICS

```
ed-metrics/
  index.html              ← Month selector hub + Sophias Served ticker
  2026/
    january.html          ← ✅ Published
    february.html         ← ✅ Published
    march.html            ← ✅ Published
    april.html            ← ✅ Published
    may.html              ← ✅ Published
    june.html             ← ✅ Published (latest)
    ...
```

---

## ⚡ PRODUCTIVITY FORMULAS

```
Eligible Volume = Total Visits − LWOT patients
Pt/Hr  = Eligible Volume ÷ (MD Hours + APC Hours)
aPPH   = Eligible Volume ÷ (MD Hours + 0.5 × APC Hours)
```

**Goals:** Pt/Hr ≥ 1.85 · aPPH ≥ 2.45

**Color coding in the group productivity card:**
- At or above goal → green (`#6ee7a0`) with ✅ ABOVE GOAL badge
- Below goal → amber (`#fdba74`) with ⚠️ BELOW GOAL badge

**Always ask for MD hours and APC hours** if not provided. Use prior month as provisional and mark with †.

---

## 🏥 HOURS REFERENCE (updated each month)

| Month | MD Hours | APC Hours | Pt/Hr | aPPH |
|---|---|---|---|---|
| January | 1,201.00 | 1,055.33 | 1.91 ✅ | 2.49 ✅ |
| February | 1,095.00 | 962.00 | 2.07 ✅ | 2.70 ✅ |
| March | 1,286.00 | 997.75 | 1.99 ✅ | 2.55 ✅ |
| April | 1,268.25 | 985.25 | 1.89 ✅ | 2.41 ⚠️ |

---

## 📋 EXCEL COLUMN MAPPING

| Field | Column | Notes |
|---|---|---|
| Check-in timestamp | `CHECKIN_DATE` | Parse as datetime |
| Check-out timestamp | `CHECKOUT_DATE` | Parse as datetime |
| Disposition | `CHECKOUT_DISPOSITION` | Classify into discharge/admit/obs/LWOT |
| Acuity (ESI) | `ACUITY` | Float 1.0–5.0 |
| Primary provider | `PRIM_PHYSICIAN` | Format as LASTNAME FI |
| Door-to-doc | `DOOR_TO_DOC` | HH:MM string → parse to minutes |
| Encounter ID | `FIN_NUMBER` | Unique key |

---

## 📊 DISPOSITION DEFINITIONS

**Discharge:** `Home (routine)`, `Acute Care Facility (Banner)`, `Acute Care Facility (non-Banne)`, `Assisted Living/Group Home`, `Home with Hospice Care`, `Home with Home Health`, `Skilled nursing facility (non-)`, `Federal /VA Hospital`, `Rehabilitation Facility`, `Long Term Care Facility`, `Pediatric facility`, `Skilled nursing facility (Bann)`, `Routine Discharge`

**Admission:** `Admit to Inpatient`
**Observation:** `Place in Observation`
**LWOT:** `Left without Treatment (LWOT)`, `Eloped (left unannounced)`, `LWOT`

---

## 🧮 CALCULATION RULES

- **LOS:** `(CHECKOUT_DATE − CHECKIN_DATE).total_seconds() / 60`
- **Cap LOS at 1,440 min (24h)** — anything over is a registration error
- **D2D:** Parse `HH:MM` string → `hours×60 + minutes`
- **Median** (not mean) for LOS and D2D metrics
- **Arrivals normalized** by distinct calendar dates, not total rows
- **DOW order:** Sunday → Saturday (dayofweek: 6,0,1,2,3,4,5)
- **Provider format:** LASTNAME FI — uppercase last name, first initial only
- **Minimum provider sample:** 15 encounters for LOS chart; no minimum for PPH

---

## 📈 STANDARD MOR SECTIONS (exact order — do not deviate)

1. **Header** — KPI strip: Total Visits + AVG Daily sub-label, Avg Daily Volume, Admission Rate, ESI 2 <25 min, Median DC LOS (h+m format), Median D2D, LWOT Rate
2. **Month navigation** — ← prev · current · next →
3. **Provider Productivity — Pt/Hr by Clinician** — individual PPH chart (highest → lowest)
4. **Provider Discharge LOS — ESI 3/4/5** — individual LOS chart (lowest → highest)
5. **Provider Productivity** — group Pt/Hr and aPPH card (dark navy gradient)
6. **Admissions & Disposition Breakdown** — table
7. **Patient Arrival Volume by Hour** — light teal bars
8. **Patient Arrival Volume by Day of Week** — green bars + gold ★ busiest day
9. **LWOT Analysis by Hour** — purple bars, total count not average
10. **ESI 2 Door-to-Doc Time by Arrival Hour** — bars + red dashed 25-min target line + ESI 2 D2D Summary card

**Pages end after ESI 2 D2D Summary. Nothing follows it.**

### ❌ PERMANENTLY REMOVED — NEVER ADD BACK
- ~~Director zone / PIN lock system~~ — caused chart rendering failures; banned permanently
- ~~Operational Insights section~~ — director eyes only, not published
- ~~Recommended Actions section~~ — director eyes only, not published
- ~~Data Quality Notes section~~ — director eyes only, not published
- ~~Predictive Staffing Trigger Analysis~~ — director eyes only, not published
- ~~Q1/YTD Trend Summary table~~ — removed for simplicity
- ~~Core Volume & Throughput Metrics section~~ — redundant with header KPIs
- ~~Volume Summary sidebar card~~ — redundant with DOW chart
- ~~ESI Distribution card~~ — removed for simplicity
- ~~D2D >120 min metric~~ — removed
- ~~Mobile leaderboard cards~~ ("Patients per Hour — Ranked Best → Lowest") — removed; ⭐ goes in chart labels instead
- ~~View toggle button~~ — removed with leaderboard

---

## 🎨 CHART COLOR REFERENCE

| Chart | Bar Color | Border |
|---|---|---|
| Hourly arrivals | `rgba(90,143,160,0.6)` light teal | `rgba(42,100,120,0.9)` |
| Day of week | `rgba(102,187,106,0.82)` green | `rgba(56,142,60,0.9)` |
| LWOT by hour | `rgba(159,122,234,0.75)` purple | `rgba(107,70,193,1)` |
| Provider LOS (≤240 min ⭐) | `rgba(45,106,79,0.82)` dark green | `rgba(27,76,56,1)` |
| Provider LOS (>240 min) | `rgba(45,106,79,0.35)` light green | `rgba(45,106,79,0.6)` |
| PPH (≥1.70 pt/hr ⭐) | `rgba(36,59,85,0.88)` dark navy | `rgba(36,59,85,1)` |
| PPH (<1.70 pt/hr) | `rgba(100,130,170,0.38)` light navy | `rgba(100,130,170,0.6)` |
| ESI 2 D2D (within 25 min) | `rgba(90,143,160,0.7)` | `rgba(42,100,120,0.9)` |
| ESI 2 D2D (above 25 min) | `rgba(192,57,43,0.75)` red | `rgba(155,44,44,1)` |

**MOR design palette (CSS vars):**
`--cream: #f2e8da` · `--header: #243b55` · `--gold: #c9a94b` · `--teal: #5a8fa0`
Fonts: Nunito (body) + Playfair Display (title)

---

## 👨‍⚕️ PROVIDER PPH CHART STANDARDS

- **Data source:** TeamHealth screenshot — always ask for this separately from the Excel file
- **Sort order:** **Highest → lowest** (best provider at TOP of chart)
- **Star threshold `PPH_STAR = 1.70`:** Providers at or above 1.70 get ⭐ appended directly to their name in the y-axis label (e.g., `"WRIGHT E ⭐"`)
- **Below 1.70:** Name only, no emoji, no negative indicators
- **Colors:** Dark navy (`rgba(36,59,85,0.88)`) for ≥1.70 · Light navy (`rgba(100,130,170,0.38)`) for <1.70
- **Reference line:** Dept cohort avg ONLY — **no goal line** (avoids making clinicians feel bad)
- **Subtitle text:** `⬛ ≥1.70 pt/hr (⭐) · 🔷 <1.70 pt/hr · Sorted highest → lowest · Dashed = dept cohort avg (X.XX pt/hr)`
- **Pill below subtitle:** Single navy pill: `📊 Dept Cohort Avg: X.XX pt/hr · ⭐ = ≥1.70 pt/hr`
- **No separate leaderboard section** — the ⭐ in the chart label IS the indicator

```javascript
const PPH_STAR = 1.70;
// Sort highest→lowest, add ⭐ to names at/above threshold
const pairs = [...].sort((a,b) => b.val - a.val);
pphNames = pairs.map(([v,n]) => v >= PPH_STAR ? `${n} ⭐` : n);
pphVals  = pairs.map(([v]) => v);
const pphBg  = pphVals.map(v => v >= PPH_STAR ? 'rgba(36,59,85,0.88)'  : 'rgba(100,130,170,0.38)');
const pphBdr = pphVals.map(v => v >= PPH_STAR ? 'rgba(36,59,85,1)'     : 'rgba(100,130,170,0.6)');
```

**pphGoalPlugin — dept avg line only:**
```javascript
const pphGoalPlugin = {id:'pphGoalLines', afterDraw(chart) {
  const ctx=chart.ctx, xScale=chart.scales.x, top=chart.chartArea.top, bottom=chart.chartArea.bottom;
  const xAvg = xScale.getPixelForValue(DEPT_AVG);
  ctx.save(); ctx.strokeStyle='rgba(42,100,120,0.7)'; ctx.lineWidth=2; ctx.setLineDash([7,5]);
  ctx.beginPath(); ctx.moveTo(xAvg,top); ctx.lineTo(xAvg,bottom); ctx.stroke();
  ctx.fillStyle='rgba(42,100,120,0.85)'; ctx.font='bold 10px Nunito,sans-serif';
  ctx.textAlign='left'; ctx.textBaseline='top';
  ctx.fillText('Avg '+DEPT_AVG, xAvg+3, top+8);
  ctx.setLineDash([]); ctx.restore();
}};
```

---

## 👨‍⚕️ PROVIDER LOS CHART STANDARDS

- **Data source:** Computed from Excel (ESI 3/4/5 discharges only, min 15 encounters)
- **Sort order:** Lowest → highest (best LOS at top)
- **Star threshold `LOS_STAR = 240`:** Providers at or below 240 min get ⭐ and dark green color
- **Above 240 min:** Light green, no emoji
- **Reference line:** 300-min goal line (red dashed)
- **Chart subtitle:** `🟢 ≤240 min · 🔵 >240 min · 300-min reference line`
- **LOS display format:** `Xh Ym` in main value (e.g., `3h 40m`), raw minutes in sub-label

```javascript
const LOS_STAR = 240;
const provBg  = provLOS.map(v => v <= LOS_STAR ? 'rgba(45,106,79,0.82)'  : 'rgba(45,106,79,0.35)');
const provBdr = provLOS.map(v => v <= LOS_STAR ? 'rgba(27,76,56,1)'      : 'rgba(45,106,79,0.6)');
```

---

## 🌐 ED METRICS INDEX PAGE (myervisit.com/ed-metrics)

### Sophias Served Ticker
- "Sophias Served" = Banner Health terminology for patients served
- Animated counter 0 → YTD total on scroll-in
- **Current total:** 25,988 YTD through June (update each month)
- Update the `TARGET` constant and month breakdown pills when publishing a new month
- Desktop: sticky sidebar (190px); Mobile (≤600px): compact horizontal strip

### Month Card Flip (Coming Soon → Published)
```html
<!-- Before -->
<a href="/ed-metrics/2026/[month]" class="month-card coming-soon">
  <div class="month-emoji">[emoji]</div>
  <div class="month-name">[Month]</div>
  <div class="month-tag tag-soon">Coming Soon</div>
</a>

<!-- After -->
<a href="/ed-metrics/2026/[month]" class="month-card live">
  <div class="new-badge">NEW</div>
  <div class="month-emoji">[emoji]</div>
  <div class="month-name">[Month]</div>
  <div class="month-tag tag-live">Published</div>
</a>
```
Also **remove** the `NEW` badge from the previous month's card.

**Month emojis:** Jan ❄️ · Feb 💝 · Mar 🌱 · Apr 🌸 · May ☀️ · Jun 🏖️ · Jul 🎆 · Aug 🌻 · Sep 🍂 · Oct 🎃 · Nov 🍁 · Dec 🎄

---

## 🏷️ HEADER ATTRIBUTION

Every MOR page header includes:
```html
<div class="meta-val" style="font-size:15px;font-weight:800;color:white;">Eric Cummins, MD</div>
<div class="meta-val" style="font-size:11px;color:rgba(255,255,255,0.5);font-weight:600;">ED Medical Director</div>
```

---

## 🚀 DEPLOYMENT PIPELINE

```bash
# Step 1: Clone repo (first session only)
git clone "https://[TOKEN]@github.com/AZEMDoc33/myervisit.com.git" site

# Step 2: Build MOR HTML file
# Output: site/ed-metrics/2026/[month].html

# Step 3: Update index hub
# Flip month card + move NEW badge + update Sophias Served ticker total

# Step 4: Commit and push
cd site
git config user.email "ed-metrics@myervisit.com"
git config user.name "Eric Cummins MD"
git add ed-metrics/2026/[month].html ed-metrics/index.html
git commit -m "Add [Month] 2026 MOR + activate [month] card"
git push "https://[TOKEN]@github.com/AZEMDoc33/myervisit.com.git" main
```

**To verify:** Use `Vercel:list_deployments` — look for `state: READY` on the latest entry.

---

## ✅ NEW MONTH CHECKLIST

### Inputs needed before starting:
- [ ] Raw Excel file (.xlsx) for the month
- [ ] MD hours and APC hours for the month
- [ ] PPH screenshot from TeamHealth (horizontal bar chart with "Mean PPH")

### Build steps:
- [ ] Run full data analysis from Excel
- [ ] Build `ed-metrics/2026/[month].html` using a prior published month as template
- [ ] **PPH chart:** Sort highest→lowest · ⭐ appended to names ≥1.70 · dark/light navy · dept avg line only · no goal line
- [ ] **LOS chart:** Sort lowest→highest · ⭐ color for ≤240 min · 300-min red dashed goal line
- [ ] **LOS values:** Show as `Xh Ym` in mc-val, minutes in mc-sub
- [ ] **Total Visits sub:** Show `AVG Daily: X.X pts`
- [ ] **Group productivity card:** Color green ✅ or amber ⚠️ per goal
- [ ] **ESI 2 D2D Summary card:** Include Banner System-Wide Initiative note
- [ ] **Page ends after ESI 2 D2D Summary** — nothing after it
- [ ] **No director zone, no PIN system, no leaderboard sections, no toggle button, no insights, no actions, no predictive staffing, no Q1 trend table, no ESI distribution**
- [ ] Push `ed-metrics/2026/[month].html` to GitHub
- [ ] Update `ed-metrics/index.html`: flip card, move NEW badge, update Sophias Served total and month pill
- [ ] Verify Vercel deployment `state: READY`
- [ ] Confirm live at `myervisit.com/ed-metrics/2026/[month]`

---

## ⚠️ CRITICAL LESSONS LEARNED — READ BEFORE EDITING ANY MOR FILE

### 1. Never remove JS blocks with greedy `.*` + `re.DOTALL`
```python
# DANGEROUS — eats everything to end of file including </script></body></html>
re.sub(r'\n// MOBILE VIEW SYSTEM.*', '', h, flags=re.DOTALL)

# SAFE — anchor to a known end boundary
re.sub(r'\n// MOBILE VIEW SYSTEM.*?(?=\n</script>)', '', h, flags=re.DOTALL)
```
**After any JS removal, always verify:**
```bash
grep -c 'new Chart(' filename.html    # must be ≥ 5
grep -c '</body>' filename.html       # must be 1
grep -c '</html>' filename.html       # must be 1
```

### 2. Never use greedy HTML removal regex across chart sections
A regex like `<div class="section">.*?Operational Insights.*?</div></div>` with `re.DOTALL`
can match from the **first** section div in the document all the way to the target string,
wiping every chart section in between. Always remove unwanted sections by cutting between
known anchor strings (e.g., `</div><!-- end report-body -->` and `<div class="report-footer">`).

### 3. After any Python edit to an MOR file, run this integrity check before pushing:
```python
checks = {
    'canvases': h.count('<canvas '),          # expect 6
    'chart calls': h.count('new Chart('),     # expect 6+
    'body close': '</body>' in h,             # expect True
    'html close': '</html>' in h,             # expect True
    'no director': 'director-zone' not in h,  # expect True
    'no pin': 'pinOverlay' not in h,          # expect True
}
```

### 4. Director zone / PIN system is permanently abolished
It caused chart rendering failures multiple times. Never add it back in any form.
Any `#director-zone`, `.lock-btn`, `.pin-overlay`, `DIRECTOR_PIN`, `openPinModal`,
`unlockDirector`, or `lockDirector` found in any file should be deleted immediately.

### 5. Always build new months as complete standalone files
Never build incrementally by patching a template with Python restructuring scripts.
Each month's HTML should be fully written from scratch using a prior month as visual reference.
If edits to existing months are needed, use targeted `str_replace` on specific lines only.


---

# 🆕 JULY 2026 SITE-WIDE UX PASS (STANDING RULES)

> All rules below are now permanent. New month pages inherit them automatically via the appended override `<style>` block (marker comment: `July 2026 mobile UX pass`) present in every month file — **copy this block forward when building July+ from a template month.**

## MOR Month Pages — new standing behaviors
- **Appended override block** near `</head>` in every month page contains: scroll-edge gradient shadows + always-visible thin scrollbar on `.chart-scroll-outer` and `.table-responsive`, 11px label floor (10px labels bumped), sticky `.month-nav`, `#viewToggleBtn` safe-area bottom offset + hide-on-scroll-down JS (guarded, near `</body>`), mobile hero KPI (`.hkpi:first-child` spans full width → 6 remaining in 2×3), and the **overflow containment fix**: `min-width:0` on children of `.grid-chart-side/.grid-4/.prod-grid/.grid-2` plus `html,body{overflow-x:hidden}`. Without min-width:0, grid children refuse to shrink and 580px charts blow out the page width (this was the ESI 2 D2D whole-page-scroll bug).
- **Swipe hints:** `<div class="scroll-hint">swipe to scroll →</div>` (mobile-only via CSS) placed before the hourly-arrivals chart wrapper and the YTD trend table wrapper.
- **All chart containers AND all tables must be wrapped** — charts in `.chart-scroll-outer`, tables in `.table-responsive`. April was missing several; now fixed. Verify on every new month.
- **Header KPI badges:** title + percentage only, never numerator/denominator fractions (standing rule, unchanged).
- ⚠️ **Script-append gotcha:** when appending blocks via Python, use real newlines — a literal `'\n'` string was once injected into pages and rendered as visible "\n" text.

## ED Metrics Hub (index.html)
- **Latest Report strip REMOVED permanently** — page opens with 📅 2026 + month grid. Do not re-add.
- Month card flip + NEW badge + Sophias ticker update process unchanged.

## Portal (myervisit.com/portal → inpatient-criteria-pdf.html)
- **6-card grid:** Inpatient vs Obs (priority), Phone Book, ED Podcasts, ED Metrics, GroupMe Archive, **Discord History (coming-soon: 45% opacity !important, grayscale, dashed border — !important required because entrance animation fill-mode otherwise overrides opacity)**.
- **EKG divider:** animated gold SVG, **2 beats with STEMI morphology (elevated ST → T)**, sits between tool grid and testimonials. Sweep every 5s then fades.
- **Staggered card entrance** (0.35s, 50ms stagger), **icon wiggle on tap** (pointerdown JS), **NEW dot** (`.new-dot` pulsing gold) goes on the ED Metrics card when a new MOR publishes — move it as part of the monthly pipeline.
- **Testimonials:** real `<button>` arrows with aria-labels; **8-second** auto-cycle.
- **Volume calendar colors:** teal/navy intensity ramp (light teal → medium teal → solid navy). NOT red/green. Eric updates calendar data manually a few times weekly — never touch the hardcoded day data.

## Directory (bgmc-directory/index.html)
- **Sticky search bar** (`position:sticky; top:10px; z-index:100`).
- **Mobile (≤600px):** table hidden, **card rows** rendered into `#dirCards` (full name incl. clinic/department strings, specialty + type badge, tel link, save button). ⚠️ CSS ordering matters: base `.dir-cards{display:none}` must come BEFORE the media query that shows it (this ordering bug once hid all mobile results).
- **Filter chips:** single horizontally scrollable strip on mobile with edge-fade mask.
- **Save contact:** `SAVE_ICON` person-add SVG (not 💾). `saveContact()` tries **Web Share API first** (cancellable native sheet; Contacts appears as destination) with blob-download fallback. Apple's vCard preview modal cannot be given a close button — the share sheet is the workaround.
- **Dedupes done (keep merged forms):** "BGMC Emergency Main Line (Main ED Phone)" is one entry (both keywords searchable); "Cerner / Physician IT Hotline 24/7" is the sole IT hotline entry; "MDA Rapid Access / Pulmonary Nodule Clinic" is the sole nodule clinic entry. The old "Key Phone Numbers" list above predates this merge.

## File-editing reminder
- `str_replace` on exact known strings only; Python plain `str.replace` on exact literals is acceptable. Never regex with DOTALL on these files.
- Integrity check before every push: `new Chart(` count ≥6 per month page, `</body>` and `</html>` present exactly once, `node --check` every inline script.


---

# 🩺 CRITERIA APP (myervisit.com/criteria) — NOV 2026 MOTION + SPEED PASS (STANDING RULES)

- **One file:** `criteria.html` (plus `sw.js`, `manifest.json`, `/fonts`, `/icons`). New features are still built as views inside `criteria.html`.
- **"Last update" date:** change the single constant `LAST_UPDATE` in `criteria.html`. It fills the pill under the hero and the footer. Bump it on every content change.
- **Routing:** every screen has a hash route (`#cat/<id>`, `#dx/<id>`, `#oou`, `#precautions[/term]`, `#mdro`, `#infection`, `#calculators`). Every render function calls `commitRoute('<route>')` before `showView()`. A new view needs both that call and a branch in `renderRoute()`, or the phone back swipe will skip it.
- **Service worker (`sw.js` v2):** `/criteria` opens from the saved copy, then refreshes in the background and posts `gw-update` (page auto reloads if untouched, otherwise shows a tap to refresh toast). Any new static file the app needs offline must be added to `PRECACHE` and live under `/fonts/`, `/icons/`, or be handled in `isStatic()`. Bump `CACHE_NAME` only when the precache list changes.
- **Fonts are self hosted** (`/fonts/inter-latin-var.woff2`, `/fonts/lora-latin-600.woff2`). Do not add Google Fonts links back.
- **Icons are PNG** (`/icons/icon-180|192|512.png`). iOS ignores SVG touch icons.
- **Keep motion minimal (Eric's call, 11.14.2026):** cards and lists open plainly with only the original soft fade. NO screen slides, NO shared element glides, NO cascading rows, NO verdict pop. Do not add view transitions or entrance animations back. Remaining motion (appended CSS block `NOV 2026 — MOTION + PERFORMANCE PASS`): tap press feedback, accordions, calculator bottom sheet, favorite star. Looping animations use finite iteration counts on purpose (battery).
- **No Calculators button on the home screen** (removed 11.14.2026). Calculators stay reachable from the home search and from their diagnosis cards.
- **Search:** `SEARCH_INDEX` is built once on first keystroke. Exact matching is unchanged; typo tolerance (`fuzzyHits`) only runs when nothing matches. Calculators are registered in `SPECIAL_SEARCH` from `CALCS` + `CALC_META`; a new calculator needs a `CALC_META` entry (category + aliases).
- **Infection tree stepper:** each `.dtree-b` branch carries `data-go` = next question number, `result`, or `end`. Keep that attribute when editing branch wording.
- **Blog images are WebP** (`images/*.webp`). Convert new artwork before adding it.
- **Version 2.3 (12.22.2026):** Home is one screen: "Obs or Inpatient?", search, OOU Exclusions + Isolation buttons, one row of favorites plus 2 recents (`renderPicks()`), 12 compact tiles. No calculator button on Home. Diagnosis cards have no verdict banner (except always-inpatient and OOU placement cards): the red Inpatient card stands alone, and not meeting it means observation. Add `obs` only where observation needs spelling out, as a string or `{aux, intro, items:[]}`. Never bring back "Otherwise appropriate for observation". Search ranks exact, name, alias, then criteria mentions; Enter opens only a sure match. No icon animations or extra motion.
- **Version 2.2 (12.21.2026):** bump `APP_VERSION` with `LAST_UPDATE`. The bottom observation banner was removed; do not add it back. `markThresholds()` highlights every cutoff in criteria, BGMC notes and `oou` lists. Searches of 1 to 2 letters match names and aliases only, and an exact alias always ranks first.
- **Contact Precautions layout (12.21.2026):** grouped by answer, not by organism type: red (active or past 12 months), amber (active only), green (okay), gray (depends). One line per organism, tap for detail. A new organism goes in the matching array in `showIDPrecautions()`; short hints live in `HINT`.
- **OOU placement cards (12.21.2026):** a `DX` entry with an `oou:{title, sub, lists}` object shows a green verdict and bullet lists instead of inpatient criteria (see `infectious-diarrhea`, `chemo-precautions`). `alsoCat:['id']` lists one card under a second category; always filter with `inCat()`. `oou` text is not searched, so add terms to `SEARCH_ALIASES`.
- **Integrity check before every push:** `node --check` each inline script, `</body>` and `</html>` exactly once.


---

# 📱 NOV 2026 MOR UX PASS — SHARED ASSETS (STANDING RULES)

> Every month page now loads three shared files. They add My Stats, the highlights card, the leaderboards, the phone layout, dark mode, and the first-open reveal. A month page with these tags needs no per-page code for any of that.

## The three files (in `ed-metrics/assets/`)
- `mor-data.js` — **GENERATED. Never edit by hand.** Per-month clinician Pt/Hr, discharge LOS (+n), department averages and header KPIs for every published month. Built by `node tools/build-mor-data.js`, which reads the month pages (`pphNames`, `pphVals`, `DEPT_AVG`, `PPH_STAR`, `provNames`, `provLOS`, `provN`, `LOS_STAR`, the `.hkpi` tiles and the productivity card).
- `mor-enhance.css` — shared styles. Loaded in `<head>` AFTER the page's inline `<style>` blocks so it wins.
- `mor-enhance.js` — shared behavior. Loaded last, before `</body>`, after `mor-data.js`.

## Tags every month page must carry (they copy forward when a month is built from the prior month)
```html
<!-- before </head> -->
<meta name="robots" content="noindex, nofollow">
<meta name="theme-color" content="#243b55">
<link rel="stylesheet" href="/ed-metrics/assets/mor-enhance.css">
<!-- before </body>, after the page's own scripts -->
<script src="/ed-metrics/assets/mor-data.js"></script>
<script src="/ed-metrics/assets/mor-enhance.js"></script>
```

## New month checklist additions
- [ ] After the month page is final (and after ANY correction to a published month's provider arrays or header KPIs): run `node tools/build-mor-data.js` and commit the regenerated `mor-data.js`. Skipping this leaves My Stats, YTD averages, trend chips, highlights and the month nav out of date.
- [ ] Do NOT edit the month nav by hand in older pages any more — `mor-enhance.js` rebuilds it on every page from `mor-data.js` (published months + the next one dimmed). The static nav in the HTML is only the no-JS fallback.
- [ ] Add a theme for the month in `THEMES` in `mor-enhance.js` only if it is missing (all 12 exist).

## What the shared script does (so it is not rebuilt per page)
- **My Stats** (in the header, above the KPI tiles): clinician picks their name once; saved in `localStorage` key `mor.me` on that device only. Shows Pt/Hr and discharge LOS for the month and YTD against the department. **No rank is shown** (Eric's call). Favorable deltas are green; unfavorable ones stay neutral white — no red/amber.
  - Dept Pt/Hr = the page's `DEPT_AVG`. Dept LOS = discharge-weighted average of the clinician values on that month's chart.
  - YTD = average of the clinician's monthly values through the page's month (LOS weighted by n); dept YTD is computed the same way over the same months.
  - YTD LOS only combines months that use the same statistic. All 2026 months are medians now: **Jan–Apr provider LOS and ESI 2 door-to-doc by hour were recomputed as medians from `All.Patients.2026.xlsx` on 11.16.2026** (they had been published as means). Never publish a mean for LOS or D2D.
- **Highlights card**: up to 3 department-level wins chosen from the numbers (best-of-year, improved vs prior month, above goal, count of ⭐ clinicians). Never names an individual.
- **Leaderboards**: one renderer for all months (creates the containers + List/Chart toggle on pages that lack them). Shows the first 10 rows with a "Show all" button (`SHOW` constant), the saved clinician's row always visible and highlighted, a gold tick at the department average.
- **Header KPI tiles**: ▲▼ change vs the prior month (from `mor-data.js`), green only when the change is an improvement. On phones the duplicate "Avg Daily Volume" tile folds into the Total Visits tile.
- **Charts on phones**: charts fit the screen width (no sideways scroll); hour axes label every 3 hours; weekday chart starts at 0; Pt/Hr chart always draws highest at the top; bars animate when scrolled into view. Any wrapper that still overflows (the YTD table) gets ‹ › arrow buttons and a "Swipe for more" tag automatically — do not add `.scroll-hint` text hints any more (the class is hidden).
- **Dark mode**: follows the phone setting (`prefers-color-scheme`). Page and header are dark navy; content cards are **light heather gray (`#d9dce1`) with dark text** (Eric's call, 11.16.2026 — dark-blue cards blended into the background). This is done by re-pointing the CSS variables inside `.chart-card, .card, .mobile-leader, .mor-hl, .metric-card`; charts keep their normal colours. The hub's month cards use the same gray.
- **YTD trend table (May+ pages)**: the Jan–Mar rows were corrected 11.16.2026 to match the month pages (the Excel reproduces the month-page headers, not the old table rows). When a past month is corrected, fix its row in every later page's table too.
- **First-open reveal**: seasonal overlay animation + toast, once per month per device (`localStorage` key `mor.seen.<year>-<month>`); afterwards a plain 0.3s fade. Overlay is `position:fixed` and uses transforms only, so layout never shifts. Footer has a "Replay this month's intro" button. Respects reduced-motion.

## Hub (`ed-metrics/index.html`)
- The Sophias ticker is now an **odometer**: digits roll inside fixed-size windows (transform only — the page cannot shift). Monthly update is unchanged: change `TARGET`, the static number in `#tickerNum`, and the month pills.
- The ticker column must be a sibling of `.months-col` inside `.content-layout` (a missing `</div>` once nested it and broke the phone order).

## noindex
- `vercel.json` sends `X-Robots-Tag: noindex, nofollow` for `/ed-metrics` and everything under it; each page also carries the robots meta tag. This keeps the pages out of search results only — it is not access control.

## Integrity check before every push (adds to the earlier list)
- `node --check ed-metrics/assets/mor-enhance.js` and `node tools/build-mor-data.js` both succeed.
- Every `<div class="section">` in a month page is balanced (Jan–Apr once had stray `</div>`s that pushed sections outside `.report-body`).
- `tools/` is excluded from deploys by `.vercelignore`.



---

# 👋 NOV 2026 PATIENT SITE REFRESH (STANDING RULES — supersedes section 1 "Design Patterns to Preserve" and the Fonts block where they differ)

- **Homepage is a hello page.** Order: `.hello` (photo + "Hi, I'm Dr. Cummins." + signature) → `#where` chooser → `#tools` → three starter posts → `#reviews` → footer. Keep it short; do not add back the 3 feature cards, the gold resources band, the count-up badge, the typewriter name, sparkles or confetti.
- **Hero photo:** one `<img>` inside `.hello-photo` in `index.html` and `about.html`. Portrait, cropped with `object-fit: cover`. After changing the photo, regenerate `images/og/default.jpg` (1200×630).
- **"Where are you right now?"** panels live in the HTML (`.where-panel[data-panel]`), shown and hidden by `script.js`. Nothing is stored or sent. A new post that fits a situation gets a line in the matching panel.
- **Fonts are self hosted:** Fraunces (headings, `font-variation-settings: 'SOFT' 100`) and DM Sans (body) from `/fonts/`. No Google Fonts links. The three phone tools carry their own inline `@font-face` because they do not load `styles.css`.
- **No emoji as icons** in headings, meta rows, cards or banners. No pill label above headings on new sections, no "→" on new buttons, no AOS / scroll-in animation (AOS was removed site wide).
- **ED Insights index is newest first.** New post = new card at the top of `.blog-grid`. Posts without artwork use `<span class="thumb-fallback">` and the image area hides itself.
- **Every patient page head carries:** favicon links (`/images/favicon.svg`, `favicon-48.png`, `apple-touch-icon.png`), canonical, and Open Graph tags. New post: copy the block and add a 1200×630 JPG in `images/og/`.
- **Floating banners:** the toolkit banner shows on `blog` and post pages only. The homepage has no floating banner.
- **Tap targets** are at least 44px; white text never sits on the light gold (`--gold`). Bands that need white text use the bronze gradient `#94691B → #7A5614`.
- **Voice (patient copy):** first person, warm, plain. Never "love", never "flag", avoid "genuinely" / "honestly", go easy on em dashes. Use years instead of "about seven years ago".
- `contact.html` and the bus-crash placeholder were removed; `vercel.json` redirects both.
