# EA Slide Builder: Interface Audit (Before)

App audited: the local Streamlit app (`app.py`), run from the copy in `EA Slide Builder - redesign`.
Test data: fictional customer "Northwind Test Labs", EA-90001, made-up tables. No real contract data was used.
Screens captured at 1440 and 1024 widths: empty, filled in, review (parsed tables open, Generate pressed with a missing field), and generated.

## AI Slop Signs

1. Emoji used as icons throughout: 📊 in the title and browser tab (app.py:34, 40), 🔧 System Check (130), 💾 Profiles and Save (221, 236), 📂 Load and 🗑 Delete (243, 246), 🛠️ Generate (256, 570), ⬇️ Download (274, 595), 🧠 CSM Insights (618), 🔴🟠🟢🔵 dots as insight priority (623), ↻ in Recompute (416).
2. Off-brand default theme: the primary button and checkboxes are Streamlit's stock red (#FF4B4B). Your greens only appear inside the slide preview. There is no `[theme]` in `.streamlit/config.toml`.
3. Em dashes in labels, captions, warnings and errors: "computed — editable", "Account profiles — save, load, batch", "fill in — usually missing", the Part 2 warning, both error messages and every insight line.
4. Marketing-style intro: "Runs **fully offline** on this PC — no internet, no telemetry, no external APIs" with bold emphasis, sitting above the work instead of in a quiet footer.
5. Placeholders that look like real entries: "EA-15725", "RTX Corporation", "02-JAN-2026", "20,000" render in nearly the same gray as typed values, so an empty form reads as filled. A real company name is used as a placeholder, and the VLM example text carries "EA-15552".
6. Mixed capitalization: "Part 1 · Paste tables", "Exhibit A · Contract details blanks", "Load example", "Save profile", "Generate batch deck" sit next to "Generate Slide".
7. Odd, internal-sounding wording: "blanks" in five headings, "(fill in — usually missing)", "(required)" written into a label, "Hint:", "Edit/add/remove rows".
8. Heavy, flat hierarchy: Part headers (about 32px bold), section headers (about 22px bold) and numbered subheads ("1. Machine Count" inside "Part 1") all shout at the same volume.
9. Uneven columns in Part 1: captions of different lengths push the three Load Example buttons and paste boxes to three different heights (worse at 1024).
10. Stock alert banners used as decoration: a yellow warning for a standing instruction, green "Slide generated." and red error boxes in default Streamlit colors.
11. One oversized number: the "% Used" metric renders at display size and outweighs every field around it.
12. Platform chrome left in: the Streamlit "Deploy" button and menu show in the top right of a private local tool.

## Web Interface Guidelines Findings

### app.py

- app.py:298, 316, 328, 345 - paste boxes use `label_visibility="collapsed"`, so there is no visible label above the field
- app.py:345 - disabled VLM box still renders full width when the checkbox is off, reads as a broken empty field
- app.py:405-425, 430-446 - placeholders are bare values, not marked as examples and not ending with "…"
- app.py:414, 419, 424 - em dashes and parenthetical notes inside field labels
- app.py:283, 289, 302, 321, 332, 376, 383, 456, 476, 493 - headings not in Title Case
- app.py:236, 243, 246, 256, 274, 295, 313, 325, 343, 595 - button labels not in Title Case or not specific ("Load", "Delete", "Load example")
- app.py:246 - Delete removes a saved profile immediately with no confirmation (flag only; changing this would change behavior)
- app.py:576-580 - validation errors appear only at the bottom after Generate, not next to Credits Used or the Machine Count box, and the field is not highlighted
- app.py:358 - the parsed-table check is collapsed by default, so the review of parsed values is easy to skip
- app.py:436 - SystemLink checkbox sits top-aligned beside text inputs and does not line up with their baseline
- app.py:462, 484 - empty data editors show one blank row with no visible "Add Row" cue (the toolbar only appears on hover)
- app.py:295, 313, 325, 570, 594 - more than one primary-looking action per step: three equal Load Example buttons, then two full-width buttons (Generate and Download) stacked after generating
- app.py:613 - slide preview is a fixed 700px frame with its own scrollbar inside the page
- .streamlit/config.toml - no theme, so focus rings, checkboxes and buttons use the default red

### Layout and Responsiveness

- At 1440 the form stretches to about 1,300px wide; short values like EP Term and Phase sit in 600px fields
- At 1024 the Part 1 captions wrap to five or six lines and push the paste boxes down unevenly
- No visible step progress: nothing tells you which part is done or what is still required

### Not Changed (Logic, Flag Only)

- "Debug licenses included" defaults to "Yes". This flows onto the slide if nobody checks it. Changing the default would change output, so it stays unless you say otherwise.
