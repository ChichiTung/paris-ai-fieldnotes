# Paris AI Fieldnotes

🔗 **Live site: <https://chichitung.github.io/paris-ai-fieldnotes/>**

> How can AI be both trustworthy and humane?

**Paris AI Fieldnotes** turns an 18-day field trip to Paris into a public resource that anyone can read, use, and build on.

The site has two entry points, *tech fairs* and *AI applications*, and is organized by the places I visit: VivaTech, Station F (F/ai), La French Tech and more. For each stop it records the problem AI products there solve, the context they are used in, and the question I brought along together with what I found. The notes can also be explored through a **sourced AI Q&A**, so readers can ask things like *"What is F/ai at Station F?"* and see where each answer comes from.

The site is **bilingual (Traditional Chinese / English)** and **open source**. Future cohorts can reuse the template and add their own fieldnotes, so each year's work builds up on one shared platform instead of ending as a one-off project.

> **Status:** This is a pre-trip prototype. Visit points and Q&A answers are currently based on public sources (listed in the site footer). On-site notes and interviews will be added after the trip.

---

## Design principle

Everything on the page follows one rule: **carry a single question to every stop, and make the answer easy for anyone to follow.** The site is about AI products that earn trust, so it tries to behave that way itself: it says where every fact comes from, labels what is still a placeholder, and lets readers move at their own pace.

## Key features

### 1. Opening: one question, framed by touch

![Opening screen with a robotic hand and the question "Can AI keep trust and warmth?"](docs/screenshots/1-hero.png)

The site opens on a single question rather than a menu. A looping video of a robotic hand sets the theme, *the point where AI reaches people*, and the question sits in the reading position at the bottom left so it is the first thing read. The three tags on the right (Tech shows · AI startups · Human–AI handoff) preview what the site covers.

If the video cannot load, or the visitor has *reduce motion* turned on, an SVG animation of two hands meeting takes its place, so the opening still works without heavy media.

### 2. Stops: each visit is a conference badge

![Carousel of colour-coded badge cards for VivaTech, Station F, La French Tech, Cité des sciences and Schoolab](docs/screenshots/2-stops.png)

Each of the five stops is drawn as a **lanyard badge**, the object every visitor wears at a tech show. This keeps the page tied to the real experience of walking a show floor, and gives each stop a strong, recognisable shape.

- Every stop has its own colour, which stays the same in the carousel, the question section and the notes grid, so readers can track a stop across the page.
- The carousel can be dragged, clicked, played automatically or moved with the → key, so it works for mouse, touch and keyboard users.
- Small floating labels (Trust, LLM, Human-in-the-loop, i18n, Open source) hint at the technical themes without adding paragraphs of text.

### 3. Main question: one question, three threads

![The badge flips into a field note while the heading reads "Trust / Data care"](docs/screenshots/3-question.png)

As you scroll, the badge **flips over to become a field note**, and the main question breaks into three threads:

| Thread | Focus |
| --- | --- |
| **Trust** | How European AI teams treat user data |
| **Handoff** | Where the line between AI and people is drawn |
| **Warmth** | Teaching AI to slow down when users are upset |

The back of every badge uses the same three-part structure: **My question → From public sources → Bringing back**. Each visit is therefore recorded the same way: what I asked, what I found, and what I will turn into action in Taiwan.

### 4. Field notes: all stops at a glance

![Grid of five colour-coded field note cards with key facts for each stop](docs/screenshots/4-notes.png)

After the story-driven sections, the notes grid puts all five stops side by side for quick comparison. Each card shows three key facts taken from the organisation's own site or from tech.eu reporting, and the **?** button jumps straight to the Q&A about that stop.

This part of the layout is inspired by how science museums such as the Cité des sciences present complex topics to a general audience: short facts, clear labels and one idea per card.

### 5. Ask the notes: a sourced AI Q&A

![Q&A panel answering "How can AI keep both trust and warmth?"](docs/screenshots/5-ask.png)

The field notes are presented as a Q&A that readers can question. They can pick a suggested question or type their own.

- **Every answer shows its source** as a chip that links to the original page. This is the same transparency the site looks for in European AI products.
- **Honest placeholders.** When there is no on-site answer yet, the reply is labelled *Updated after the trip* rather than filled with guesses, and a note under the questions states that the current content is sample content.
- The dark panel deliberately breaks from the light sections above, to show that this part works differently: here the reader asks the questions.

---

## Built with

- **One HTML file, no build step.** Plain HTML, CSS and JavaScript, so anyone can fork it and edit it without installing anything.
- **Bilingual in place.** The 中 / EN toggle swaps every label, stop, note and answer without reloading the page.
- **Accessible by default.** Keyboard navigation, `aria-live` updates for changing headings, and a reduced-motion fallback for all animation.

## Reuse the template

1. Fork this repo.
2. Edit the stops, notes and Q&A entries in `index.html` (the `STOPS`, `STEPS` and `QA` arrays).
3. Publish from the `main` branch under **Settings → Pages**.

## Files

| File | Description |
| --- | --- |
| `index.html` | The site itself (a single HTML file) |
| `assets/hero.mp4` | Opening video, hosted in the repo so it always loads with the site |
| `docs/screenshots/` | Screenshots used in this README |

---

Yuan-Chi Tung · *Paris Startup Dreamers* field trip programme (M-2-6)
