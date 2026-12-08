# Learning outcome

Project: **Valence** — a landing page plus an interactive 3D periodic table that
installs like an app.

Repo: `https://github.com/Shams-Faiyaz/interactive-periodic-table`
Live: `https://interactive-periodic-table-chi.vercel.app/`
Written: 22 August 2026

---

## 1. What I built

Two pages that share one folder.

* `index.html` is the landing page. Soft clay style. Hero, about section, install
  guide, keyboard shortcut panel, launch section, footer.
* `table.html` is the actual app. All 118 elements floating in 3D. You can spin
  them, search them, colour them by any property, sort them, filter them, and
  click one open to see its Bohr model, its orbital shapes, its orbital diagram
  and its data.

It is a Progressive Web App, which means the browser can install it to a home
screen or a desktop and it keeps working with no internet after the first visit.
`manifest.json` describes the app and `sw.js` is the service worker that stores
the files for offline use.

There is no build step, no npm install and no dev server. I double click a file
and it opens. The only outside code is loaded from a CDN inside `table.html`:
three.js r128, tween.js 18.6.4, `CSS3DRenderer.js` and `OrbitControls.js`.

Rough size of what came out of it:

* `table.js` about 81 KB
* `elements-data.js` about 55 KB, which is the data for all 118 elements
* `table.css` about 44 KB
* `index.css` about 14 KB
* The first commit alone was 18 files and 3,219 lines.

---
## 2. Where the idea came from

The idea started as a picture in my head, not as a spec. I wanted the periodic
table to stop being a flat poster on a classroom wall. I wanted it to be a thing
you could grab and turn.

The About section on my own landing page is the shortest version of the reason I
started:

> "a developer who wanted to help students actually enjoy learning chemistry, so
> this free, interactive 3D periodic table got built. All 118 elements, their
> structures and trends, in one place."

Everything else grew out of that one image. If the table is a 3D object, then it
can also be a sphere. If it can be a sphere, it can be a helix, and a plain grid.
That is where the four views came from. If each card is a real object, then
clicking one should open the atom itself, so the Bohr model tab came next. If I
have real numbers for every element, then I can paint the whole table by any of
those numbers, which turned into the colour by menu with ten modes. And if I have
melting and boiling points, then a temperature slider can melt or boil a whole
period in front of you. That is the feature I am happiest with, because it is the
one you cannot do on paper.

I did not plan all of this on day one. Each feature came from asking "what does
this thing already make possible" about the feature before it.

---

## 3. How I used Claude Code

Claude Code is the terminal tool. It sits in the project folder, reads and edits
the real files, and runs commands. This is what it was for:

* **The heavy refactor.** Splitting one enormous file into `index.html`,
  `index.css`, `index.js`, `table.html`, `table.css`, `table.js` and
  `elements-data.js` is exactly the kind of job that is boring and easy to get
  wrong by hand. It touched every file at once and kept everything working.
* **Debugging by tracing, not by guessing.** The atomic mass bug needed someone to
  follow the value from `elements-data.js` into `propRange()` and notice the type
  was wrong. That is a read the whole chain job.

---

## 4. What I actually learned

**Technical**

* Why a wrapper element exists. You cannot animate a node that a renderer rewrites
  every frame. You wrap it and animate the wrapper.
* Data type discipline. Storing numbers as strings cost me a whole feature that
  looked fine until someone selected it.
* What a service worker really does, and why a network first strategy for HTML
  stops a changed page getting stuck on an old cached copy. Also that changing
  `sw.js` means bumping the `CACHE` name, `periodic-3d-v7` to `periodic-3d-v8`,
  or old caches never clear.
* That a PWA install needs HTTPS, so `file://` will never install and that is
  expected behaviour, not a bug.
* That a Firebase web API key is public by design, and the real protection is
  restricting it by website and by API in the Google Cloud console.
* Accessibility is not a bolt on. Every animation in the polish pass is gated
  behind `prefers-reduced-motion`, and the controls carry `aria-label` and
  `role` attributes.

**About building things**

* Cutting a feature can be the best commit. Removing Firebase login made the
  product better.
* Two commits and about two hours separated a working thing from a thing that
  feels good. The second half is not optional.
* Write the setup file while you still remember the steps.
* Mobile is a second full round of work, not a resize.

**About working with AI**

* It is much better at "here is my file, this specific thing is broken" than at
  "build me an app". The three bug fixes are precise because the symptoms were
  precise.
