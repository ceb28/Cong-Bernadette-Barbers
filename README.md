# Office of Cong. Bernadette S. Barbers — Official Portal

Professional data-driven public information and transparency portal.

## How to view

Open with VS Code Live Server, or run:

```bash
npm install
npm start
```

Then open:

```text
http://localhost:3000
```

## Where to edit content

- `data/legislation.js` — House Bills and PDF links
- `data/projects.js` — Projects, budget, status, completion, photos, documents
- `data/reports.js` — Transparency reports and downloadable files
- `data/media.js` — Media/news cards

## Where to put photos and PDFs

- Photos: `assets/images/`
- Documents/PDFs: `assets/docs/`

## New in this version

Added 7 House Bills to the Legislative Work section:

- HB 00068 — Cityhood of Claver
- HB 00069 — Surigao City Special Economic Zone and Freeport
- HB 00071 — Agricultural Land Classification
- HB 00072 — Additional RTC Branches in Surigao del Norte
- HB 00074 — Strengthening Drug Prevention and Control
- HB 00923 — Benefits and Privileges for Junior Citizens
- HB 00077 — Anti-Political Turncoatism Act

Includes search, category filters, bill cards, and clickable PDF buttons.


Update: Legislative Work now includes 18 House Bills with searchable cards, category filters, and PDF links.


Master v3 update: merged 18 House Bills with MAIFIPP Transparency Report dashboard, report preview image, patient/amount charts, and download/view buttons.


## Master v3 Media Center Merge

Merged 10 Media Center entries into the original portal. Media cards appear on the main homepage under #media and each Read More button opens an article page under /media/.


## Photo Gallery Update
Added `photo-gallery.html`, `js/gallery.js`, album cards, full gallery wall, category filters, and image lightbox using existing Media Center photos.


## Project Update #001
Added Education project: Two-Storey Six-Classroom Building at Manjagao National High School, completed and turned over, with 4 project photos.


## Committee Memberships Update
Added a professional Committee Memberships section under About/Profile with 15 committee assignments, 1 Vice Chairperson position, and 20th Congress stats.


## Public Assistance Page
Removed the homepage Committee Memberships section and added `public-assistance.html` as a separate citizen-facing services page. Added Assistance link to navigation.


## Official Facebook Page
Added official Facebook page link across Contact, Footer, Public Assistance, and Photo Gallery areas:
https://www.facebook.com/profile.php?id=61576335344373


## Separate Legislative Work Page
Moved full House Bills archive to `legislative-work.html`. Homepage now shows only a Legislative Work preview with a button to open the full archive.


## Fixed Legislative Hero
Added actual image element for the Legislative Work page hero using `assets/images/legislative/house-plenary-hero.png`, ensuring the image displays reliably online.


## Legislative Overview Cards
Added three overview cards below the Legislative Work hero: House Bills Filed, Priority Legislative Measures, and House Committees. Reduced the blank space before the bill cards.


## Legislative Spacing Fix
Reduced the large blank gap between overview cards and House Bill cards on the Legislative Work page. Hidden duplicate summary block on the full legislative page since the overview cards already provide the key summary.


## Principal and Co-Authored Bills
Updated Legislative Work page with author-type tabs, statistics (28 total / 18 principal / 10 co-authored), and added 10 co-authored House Bills.


## Global Search Bar
Added a search bar in the navigation beside the Contact button. Search covers House Bills, Projects, Media Center entries, Transparency Reports, and main pages. Also increased spacing between the brand block and navigation.


## Header Layout Fix
Moved the search bar to the right side after the Contact button and adjusted brand/navigation spacing to prevent the office name and district text from wrapping vertically on desktop.


## Modern Search Bar Polish
Restored the premium rounded search bar styling while keeping the fixed header alignment and right-side placement after the Contact button.


## Dedicated Projects Page
Added `projects.html` as a full projects archive with hero section, project statistics, search/filter controls, per-project image carousels, and project detail modal. Homepage now links Projects navigation to the dedicated page.


## Cleaned Placeholder Projects
Removed unverified placeholder projects from `data/projects.js`. Only the verified Manjagao National High School classroom building project remains. The dedicated Projects page, carousel, search, filters, and modal system remain ready for future verified projects.


## Mobile Navigation Fix
Optimized the hamburger menu on mobile: fixed overlay drawer, shorter spacing, scrollable menu, preserved search inside menu, and prevented content from being blocked awkwardly while menu is open.


## Desktop Restore / JS Syntax Fix
Fixed a JavaScript syntax issue in the mobile menu close handler that prevented homepage dynamic content from rendering. Added desktop safety CSS so the mobile drawer rules do not affect desktop layout.


## Media Article Share Buttons
Added news-style sharing tools to all Media Center article pages: Facebook share button, Copy Link button, Open Graph tags for Facebook previews, and Twitter summary card tags.


## Static Assistance Chatbot
Added a static FAQ chatbot to the Public Assistance page. It answers common Bisaya+English questions about medical assistance, educational assistance, office address, office hours, email, Facebook page, and contact information. No backend/API required.


## Enhanced Assistance Chatbot UI
Polished the Public Assistance chatbot with a modern chat widget style, status indicator, cleaner bubbles, premium quick question chips, AI guide disclaimer, and smoother mobile spacing.


## Website Knowledge Base Chatbot
Upgraded the floating AI assistant from FAQ-only responses to a local website knowledge-base bot. It now searches data from legislation, projects, media updates, transparency reports, assistance requirements, and office information. No backend/API required.


## Constituent Hero Carousel
Replaced the homepage static portrait hero with a full-width constituent photo carousel using five public service images, autoplay, arrows, navigation dots, and responsive overlay text.


## Clean Floating AI Widget
Removed the large 'Ask Badette AI' pill label that overlapped with the open chat panel. Replaced it with a clean circular floating chat icon. When clicked, only the polished chat panel appears, with a cleaner Messenger-style layout.


## Project Map Option A
Replaced the redundant Project Archive listing with a primary Interactive Project Map section. Current demo uses the verified Manjagao National High School project under Surigao City / Brgy. Manjagao.


## Scalable Project Map Demo
Demo assumes 8 projects under Surigao City to preview how the map works when many projects exist in one city/municipality. The panel shows summary + first 4 projects, then opens a project browser drawer for all projects.


## Premium Motion Layer
Added scroll reveal animations, hero Ken Burns image motion, subtle button/card hover transitions, AI bubble pulse, animated counters, project map hover glow, mobile menu motion, and reduced-motion accessibility support.


## Signature Writing Animation
Added a signature-style writing entrance for the homepage `#SerbisyongMayPuso` hero slogan using static CSS/JS only. Includes reduced-motion fallback and a fail-safe so text remains visible if animation is interrupted.


## Bb. Surigay 2026 Media Update
Added Bb. Surigay 2026 Grand Coronation Night article to Media Center with photo gallery, winner list, speech quote blocks, and Facebook share metadata.


## Project Sharing Update
Added project-specific Copy Link and Share on Facebook controls using URLs like projects.html?project=PROJECT_ID#projectMap. Shared links open the selected project modal automatically.


## Media Archive + Featured Post Update
Added Media Archive page and homepage Featured Post system. Bb. Surigay 2026 is featured until July 1, 2026; older news is accessible through media-archive.html and site search results now link directly to each article.


## Featured Carousel Update
Featured Post section moved directly under the hero, replacing the previous About section. Five existing Media Center articles are marked as active featured posts with staggered featuredUntil dates, and the homepage now displays them in an automatic carousel while active.


## CMS
See `CMS_SETUP.md`. Admin portal: `/admin/`.
