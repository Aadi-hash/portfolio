# Improvements

Working list for [aadi-hash.github.io/portfolio](https://aadi-hash.github.io/portfolio/).
Part 1 is what is left from the current plan. Part 2 is a list of less common ideas worth trying.

Status keys: **[me]** can be done without new material · **[you]** needs material only Aaditya has ·
**[opt]** optional, decide first · **[backend]** needs a small server or third-party service.

---

## Part 1 — Remaining from the plan

### Already done (for reference)

- Link previews: title, description, `og.png` card, favicon, theme colour, canonical URL, JSON-LD.
- Playable demo on each project sheet (waste bins, serve speed, Pintos scheduler, quantum gates).
- One link per project: `#detail-a` … `#detail-d`.
- Keyboard: `1`–`5` sheets, `P` paper, `←`/`→` projects, `Esc` close.
- Paper choice remembered; print layout as a two-page document.
- README and repository website field.

### Proof for the projects **[you]**

The biggest gap. Visitors like the site but follow or hire for the work.

- [ ] **My part**: two or three lines per project on what you built or decided yourself.
- [ ] **One image or short clip per project**: app screen, pose overlay on a serve video, Pintos test run
      in a terminal, a notebook plot. Shown as a photo clipped to the drawing.
- [ ] **Links**: repo and/or live demo per project, or "private / coursework".
- [ ] **One honest number** where it exists: model size on device, accuracy, latency, tests passing.
- [ ] **Correct the drafted text**: Brief, Approach and "Where it stands" on each sheet.
- [ ] **Résumé PDF** (`resume.pdf`), so the Résumé link can return.
- [ ] **A "currently" line** in the Profile sheet: where you study, what you are looking for. Only if you
      want it public.
- [ ] **Fifth sheet**: the golf project, if it can be shown.

### Speed and robustness **[me]**

- [ ] Run Lighthouse (mobile) and record the scores before and after.
- [ ] Load three.js only after the first paint, so the cover text appears sooner.
- [ ] Shorten the loader on repeat visits.
- [ ] Check every canvas pauses when off screen or in a background tab, to save phone battery.

### Accessibility **[me]**

- [ ] Focus order through the sheets and the detail overlay; focus returns to the card after closing.
- [ ] Visible focus ring on the 3D canvases; arrow keys rotate the focused model.
- [ ] A text description for each model (what it shows), for screen readers.
- [ ] Contrast check for the white-paper mode and the orange accent on blue.
- [ ] Respect `prefers-reduced-motion` everywhere (skip plot-in, stop auto-rotation).

### Finishing touches **[opt]**

- [ ] Sound, off by default: a pen-plotter tick while lines draw, a thud for the stamp. Clearly labelled
      toggle.
- [ ] A hidden extra, e.g. typing `REV` reveals a revision cloud with a short personal note.

### Reach **[you] [opt]**

- [ ] Put the link on your GitHub profile README and in LinkedIn "Featured" (I can write the text).
- [ ] Check the preview card in LinkedIn Post Inspector and by pasting the link in a chat.
- [ ] Custom domain (e.g. `aadityalahori.dev`) pointed at GitHub Pages. Costs a yearly fee.
- [ ] Privacy-friendly visit counting, only if you want numbers.

### Easier updates **[me]**

- [x] Local clone with SSH push (`~/portfolio/site`), set up together with this file.
- [ ] Move edits to the clone so changes go out with `git commit` + `git push` instead of API uploads.

---

## Part 2 — Uncommon ideas

### What is already common (avoid copying)

From reviewing current showcases (Awwwards, Muzli's yearly list, Figma's and Hostinger's example
round-ups, Killer Portfolio), these concepts are now widespread. Each was memorable when it first
appeared:

- A fake terminal that you type commands into.
- A fake desktop operating system with windows and a start menu.
- A 3D world you drive or walk through (Bruno Simon's car portfolio made this famous).
- A chatbot "ask me anything" about the owner.
- Heavy WebGL distortion and liquid transitions for their own sake.

The blueprint concept already stands apart. The ideas below build on it and on the projects instead of
adding another theme.

### A. Make the projects provable in the browser

These turn claims into something the visitor can check for themselves. Rare on student portfolios.

1. **Real waste classifier on the visitor's camera.** Export the model to ONNX or TensorFlow.js and run it
   in the page. The visitor holds a bottle or a banana peel to the camera and the drawing lights the bin.
   Nothing leaves the device, which proves the "on-device" claim better than any sentence.
   *Effort: medium. Needs: the trained model.*
2. **Pose estimation on the visitor's own serve.** The visitor drops in a clip of their serve (or shadow-serves
   on webcam); an in-browser pose model draws the skeleton in blueprint lines and marks the contact point,
   the way your project does. *Effort: medium–high. Needs: your pipeline's key steps.*
3. **Boot the actual Pintos build in the page.** In-browser x86 emulators such as v86 can boot small OS
   images. A "Power on" button on the Pintos sheet that boots your kernel and runs a test is a strong,
   very uncommon proof. *Effort: high. Needs: a bootable image; check the course allows publishing it.*
4. **Proof links per skill.** Each line in the Bill of Materials links to the exact lines in a public repo
   where that skill is used (a GitHub permalink), labelled like a drawing reference: `SEE REPO › file › L42`.
   *Effort: low. Needs: public repos.*
5. **"As designed / as built" on each sheet.** Two short columns: what you planned and what actually happened,
   including what broke and how you fixed it. Engineers trust honest postmortems more than polished claims.
   *Effort: low. Needs: your notes.*

### B. Use the drawing concept more deeply

6. **Two depths of explanation.** A switch in the title block: `READER: RECRUITER / ENGINEER`. The same sheet
   shows a two-line summary or the full technical detail. Useful and rarely done. *Effort: low.*
7. **Living revision table.** The revision block fills itself from the repo's commit history (GitHub API), so
   every update to the site appears as `REV E — added Pintos boot demo — 2026-12-03`. The drawing visibly
   keeps changing. *Effort: low.*
8. **Visitor "approvals" as a guestbook.** The stamp becomes a sign-off: a visitor leaves a name and a short
   note and it appears as a signature in an approvals table, after you moderate it. Could run on GitHub
   Discussions (via giscus) to stay free. *Effort: medium. [backend]*
9. **Redline mode.** A red pen lets visitors circle part of the drawing and attach a comment, like a design
   review. You read them as feedback. *Effort: medium–high. [backend]*
10. **Download the drawing.** Each project sheet exports as a real SVG or DXF drawing file with a proper title
    block. A small, very on-theme detail engineers will enjoy. *Effort: low–medium.*
11. **One infinite drawing.** Replace scrolling with one large zoomable sheet. Projects are detail callouts
    ("DETAIL B, SEE SHEET 3") that you zoom into. *Effort: high; keep a normal scroll fallback for phones.*
12. **Margin notes in handwriting.** Small pencil notes beside the formal text ("rewrote this scheduler three
    times"). This adds personality without breaking the engineering look. *Effort: low. Needs: your notes.*

### C. Make it about the visitor

13. **A drawing of the visitor's own device.** One sheet reads what the browser exposes (CPU cores, memory
    class, GPU name, screen size) and draws it as a stack like the cover: "YOUR MACHINE". Computed
    locally, nothing sent. It ties straight back to OS and systems work. *Effort: low–medium.*
14. **Paper that follows the clock.** The sheet warms slightly in the evening like paper under a desk lamp,
    and the 3D models' shading follows the visitor's local time of day. *Effort: low.*
15. **Continue on your phone.** A small QR code in the title block opens the same sheet on the visitor's
    phone, so a link seen on a laptop is easy to keep. *Effort: low.*

### D. Play

16. **"Build the stack" mini game.** The cover's exploded layers fall in random order and the visitor
    drops each into place (silicon, kernel, runtime, model, interface). Wrong order shakes and shows why.
    An original, small game that teaches what the stack means. *Effort: medium.*
17. **Entangled visitors.** On the quantum sheet, two people who press "Entangle" at the same time are paired;
    when one measures, the other's qubit collapses to the matching state on their screen. Memorable and
    shareable. *Effort: medium. [backend], realtime.*
18. **Drafters online.** Other visitors' cursors show as faint pencil marks moving on the sheet, with a count
    in the title block ("2 DRAFTERS ON SHEET"). *Effort: medium. [backend], realtime.*

### E. Small, cheap and distinctive

19. **Sheet weight in the title block.** Show the page's real size and load time ("SHEET WT 180 KB ·
    0.8 S"). This shows you care about performance without saying so. *Effort: low.*
20. **A `/now` sheet.** What you are working on and learning this month, dated. A long-standing personal-site
    convention (see nownownow.com) that recruiters rarely see on student portfolios. *Effort: low.*
21. **Poster print.** A second print style that lays the whole site out as one A2 drawing poster PDF, for
    career fairs or a wall. *Effort: low–medium.*

### Suggested first picks

If only three: **1** (camera classifier) for proof, **6** (recruiter / engineer switch) for usefulness, and
**16** (build the stack) for delight. **4**, **7** and **19** are each about an hour and worth doing anyway.
