# Agent rules and project notes

## Goal

Gati is a frontend-only sample website for physiotherapy and rehab clinics, shown to clinic owners in Lucknow to sell them a website. React, Vite, Tailwind. English and Hindi (switch in the header). No backend. It is a separate demo from Rahat (bone and joint clinic with a doctor), Muskaan (dental) and CareUHere (general clinic): the owner wants one site per specialty.

- Live: https://aman-0402.github.io/Gati/
- Code: https://github.com/Aman-0402/Gati
- Look: "measured movement". Graph paper, ink, one green accent, Anybody (a width-axis font, so headings can open up like a joint) and Instrument Sans. Resistance-band colours (yellow, red, green) appear only as effort chips (Light, Medium, Strong). Content width at most 1450px. Phones from 320px.

## Editing

- Name, phone, address, hours, therapists, kinds of care (with sample prices), session packs, the sample progress card and the "Website by" line: `src/site.ts`. Registration numbers: `src/registration.ts`.
- Pages: `src/pages/` (Home, Exercises, Treatments, Book, About, Contact, NotFound). One HTML file per page (`index.html`, `exercises/`, `treatments/`, `book/`, `about/`, `contact/`), each with `data-page`. A new page needs its HTML file, an entry in `build.rolldownOptions.input` in `vite.config.ts`, an entry in `PAGES` in `src/clinic.ts` and one in `views` in `src/App.tsx`. Use `href(id)` from `src/clinic.ts` for links between pages.
- Pose engine: `src/pose/engine.js`. A body is a set of segments with ABSOLUTE screen angles (0 down, 90 right, 180 up, -90 left; y grows downward; the floor is y = 0). `skeleton(pose)` gives every joint, `shapes(pose)` the tapered outlines, `reach()` is a two-bone solve, `plant()` keeps an ankle planted, `blend/along/repAt` animate. The same skeleton drives the SVG figures and the 3D mannequin. Tested in `test/pose.test.mjs`.
- Exercises: `src/pose/exercises.js`. Each has an area, a level (1 to 3), sets, reps, hold, why, three steps, a "Stop if" line, which body parts are highlighted (`work`), props and two or three key poses. Add one there, then give its text Hindi in `src/hi.js`. `test/data.test.mjs` checks the shape.
- Goniometer movements: `src/pose/moves.js` (knee, shoulder forward, shoulder side, elbow, hip, neck). Each has a typical range, a maximum, a crop box and a `pose(angle)` function. The typical values are textbook adult values and the tool is a drawing, not a measurement; the page says so.
- Figures: `src/components/Figure.tsx` (SVG), `RangeTool.tsx` (the draggable goniometer), `Stage.tsx` (animated viewer with a lazy 3D view through `Mannequin.tsx` and `src/three/mannequin.ts`), `ExerciseRow.tsx` (start and end pair), `Sheet.tsx` (My sheet: sets and reps, print with `window.print()` and a print-only layout, WhatsApp text), `Progress.tsx` (sample chart).
- 3D starts by itself on a wide screen with a mouse and a real graphics chip (`src/wants3d.ts`), and on a tap everywhere else. Reduced motion shows Start and End instead of animation.
- Booking: `src/components/Appointment.tsx` (validation and the WhatsApp message are in `src/logic.js`, tested). Links like `book/?treatment=assess&note=...` fill the form. A home visit asks for an address and adds the extra charge from `CLINIC.home`.
- Hindi: every visible text goes through `t()` or `rich()` from `src/i18n.tsx`; the English text is the key and its Hindi is in `src/hi.js`. Words that `logic.js` builds into sentences are in `src/locale.js`. `test/hi.test.mjs` fails if a `t("...")` text, or a sentence kept in a data file, has no Hindi. In dev, `window.__missing` lists any English text shown in Hindi without a translation. The Hindi was written by the assistant: have a Hindi speaker read it before a client sees it.
- Opening: `src/components/Loader.tsx`, a goniometer arm sweeps to 135 degrees with a counter, then the name opens up. Once per visit; `?intro` replays it; reduced motion skips it.
- Commands: `npm run dev` (port 5191), `npm test`, `npm run check`, `npm run build`.

## Rules

- After every change, add a Progress entry below, then commit and push to `origin/main` without waiting to be asked.
- No `Co-Authored-By` line or other co-author or tool attribution in commits.
- Keep `noindex`: the clinic is fictional. No real clinic's or therapist's name, no made-up phone number (the one in `src/site.ts`, 9852104967, is the developer's own and public), no invented reviews, ratings, patient counts or qualifications. Prices and registration numbers are samples and say so on the page.
- Physiotherapists are shown by name with their degree and no "Dr.". Whether a physiotherapist may use "Dr." differs by state and has been disputed, so a real clinic must check the state council's rule.
- No photos of people. Every picture is drawn (SVG and the 3D mannequin). Nothing is loaded from other sites except the map, and only when asked.
- This repository is public: no lead data, no secrets.
- Respect `prefers-reduced-motion`. No sideways scroll from 320px to 2560px.
- Exercise and condition text is general guidance written for a sample site. A real clinic must have its own physiotherapists check every exercise, "Stop if" line, typical range and emergency line before it goes live.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one. The Hindi is in `src/hi.js`; a test fails if it is missing.

## New clinic checklist

Making this site for a real clinic (do not push a real clinic's data to this public repo; work in a copy):

1. `src/site.ts`, `src/registration.ts` and `src/hi.js`: name, tagline, phone without +91, address, `mapQuery`, hours, therapists and kinds of care, with Hindi for every new text. Keep names, qualifications, treatments and prices exactly as the clinic confirms. Have the physiotherapists check `src/pose/exercises.js` and `src/pose/moves.js`.
2. Registration: the clinic's own registration number under the state's Clinical Establishments rule, and each therapist's council number. Check the council's name and the title they may use.
3. `public/og.jpg`: redraw the 1200x630 share image with the new name.
4. Web address: `base` in `vite.config.ts`, the `/Gati/` links in the page HTML files (`og:url`, `og:image`), and `.github/workflows` if the repository name changes.
5. Remove the `noindex` meta tag, and add the clinic's real photos if it has them.
6. `npm test`, `npm run check`, `npm run build`, then check Home, Exercises and Book at 390 px.

## Progress

- 2026-12-30: first version. Made for Uttar Pradesh clinics (Lucknow sample address, registration section on About). Six pages, English and Hindi. A draggable goniometer on Home (six joints, typical range band, tied to booking), a pose engine that draws and animates a body from segment angles, sixteen home exercises as moving figures with a flat and a 3D view, a print and WhatsApp exercise sheet, eleven kinds of care with sample prices and packs, a sample progress card, booking with therapist, place (clinic or home visit), session and pain score on WhatsApp, and an opening where a goniometer arm sweeps to 135 degrees.

- 2026-12-30: owner said the "Open now" pill with a pulsing dot on Home looks AI generated. Removed it, and the same pill look on Contact (now plain text), the dot in the footer and the lime "Today" badge. Open or closed is shown as plain text only. Also: opening shortened to about 2.7 s (LCP), the two main fonts are preloaded in the build (CLS), Sixteenth exercise added (single leg stand) so every body part has two or more. Lighthouse 100, 100, 100 on every page (SEO is lower on purpose: noindex).

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it. Keep `LICENSE`, the README section and the package.json author and license fields.

## Photos (2026-12-31)
Real stock photos from Pexels (free licence) now fill a Home section ("Hands on, then measured", three tiles with band-colour offset shadows), the two therapist cards and an About banner. They live in `public/photos/` and are credited in `PHOTOS.md`. They are stand-ins and do not show this clinic. Footer says "Stock photos stand in for the real clinic." (Hindi in `src/hi.js`). The earlier "no photos" rule is replaced: use free-licence photos, credit them, and keep the drawn figures for the exercises. Keep Tailwind shadow classes out of inline `style` strings in data-scanned files (the Hindi test reads them).
