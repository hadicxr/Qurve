# Qurve

**A NUST GPA estimator for relative grading, filled in straight from Qalam.**

**live at → [qurve.cwypt.dev](qurve.cwypt.dev)**

Qurve compares your marks to the class average, turns that gap into an estimated letter grade per course, and shows your GPA now and after finals. One tap on a bookmarklet pulls your courses, marks, class averages and weightages out of Qalam, so you don't type anything.

> Qurve gives an estimate based on adjustable, guessed cutoffs. It is **not** an official NUST GPA and is not affiliated with NUST.

## Features

- Import all enrolled courses from Qalam with one bookmarklet
- Marks, out-of marks, class averages, weightages and credit hours filled automatically
- Courses with a lab merge into one course (lecture 70%, lab 30%)
- GPA now, and GPA after finals using a "finals vs class average" slider
- Editable grading scale (A, B+, B, C+, C, D+, D, F cutoffs)
- Add, edit and delete courses and categories manually
- Dark theme, works on phone and desktop
- Everything saves in your browser (`localStorage`)

## How to use

1. Open the site and drag the **Qurve import** button to your bookmarks bar (on a phone, bookmark the page and paste the bookmarklet code as the bookmark's URL).
2. Log in to Qalam and tap the bookmark. It copies your course data.
3. Come back to Qurve, paste into **Import from Qalam**, and press **Import**.
4. Move the finals slider and tweak the grading scale to match your university's cutoffs.

## Privacy

Qurve is a single static page with no backend. The bookmarklet runs inside your own logged-in Qalam session, copies the data to your clipboard, and you paste it into the page. Nothing is sent to any server, and your Qalam password or session is never touched.

## Tech

- HTML, CSS and vanilla JavaScript in one file (`index.html`)
- Browser `localStorage` for saving
- Bookmarklet that reads Qalam's gradebook pages
- Hosted on Vercel / GitHub Pages

## Run locally

```bash
git clone https://github.com/hadicxr/qurve.git
cd qurve
# open index.html in a browser
```

## Limitations

- Built for NUST's Qalam. If Qalam changes its HTML, the bookmarklet may break.
- Grade cutoffs are guesses and differ by course, so treat results as an estimate.

## say hi

- github: [@hadicxr](https://github.com/hadicxr)
- linkedin: [hadi-qureshi](https://www.linkedin.com/in/hadi-qureshi)
- x: [@hadicxr](https://x.com/hadicxr)
- discord: `cwyptski`

still early in the journey, but there's a whole lot to explore. stay a while :)
   <p align="center">
     <img src="favicon.png" width="72" alt="cwypt">
     <br>
     <sub>made by hadi · cwypt</sub>
   </p>
