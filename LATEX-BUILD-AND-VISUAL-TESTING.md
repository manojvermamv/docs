# Building and visually testing LaTeX documents

A tool-neutral workflow to edit a LaTeX document, compile it, and check how the result looks.
It works for any document (resume, paper, report, poster) and for a person or any automation
agent. There are two ways to compile:

| Route | Use when | Needs |
|---|---|---|
| **A. Overleaf in a browser** | No LaTeX installed on the machine | An Overleaf account, signed in by its owner |
| **B. Local compile (headless)** | Repeatable or unattended runs, CI | A LaTeX engine such as `tectonic`, plus `pdftoppm` |

## Rules

1. **The file in version control is the source of truth.** Overleaf is a scratch area: once a
   change looks right there, copy the whole file back and commit it.
2. **The account owner signs in.** Never type, store or log passwords, 2FA codes or session
   cookies, in files or anywhere else.
3. **Keep private projects private.** A document with personal data (phone, date of birth,
   address) stays in a private project: no sharing links, no publishing.
4. **Edit through the editor's own controls** (typing, find and replace). Reading the document
   with a script is fine; writing to it with a script is not.
5. **Measure, don't guess.** Judge layout from positions measured on the rendered PDF, not from
   estimates of font widths.

## Route A: Overleaf in a browser

Works the same by hand or with any browser-automation tool (Playwright, Puppeteer, Selenium or an
agent's browser).

1. **Open the project URL.** If the editor loads, the session is signed in; otherwise the owner
   signs in.
2. **Check the main document:** Menu (top left) → **Main document** must be the file being edited,
   or the PDF shows a different file.
3. **Read the file** (Overleaf's editor is CodeMirror 6), to see exactly what is there:

   ```js
   document.querySelector('.cm-content').cmView.view.state.doc.toString()
   ```

4. **Edit.**
   - Whole-file replacement: click in the editor, `Ctrl+A`, then paste or type the new content.
   - Small changes: click in the editor and press `Ctrl+F`. The panel at the bottom has
     **Search for**, **Replace with** and **Replace All**. Press `Ctrl+A` in each field before
     typing. Text is matched literally (regex is off), so backslashes and braces are typed as
     written.
   - After each change, read the file again (step 3) and confirm the expected number of matches.
5. **Compile:** click in the editor and press `Ctrl+Enter`, then wait for the PDF (a few seconds).
6. **Check the log.** Errors and Warnings must both be 0:

   ```js
   [...document.querySelectorAll('[role=tab]')].map(e => e.textContent.trim())
     .filter(t => /Errors|Warnings/.test(t))
   ```

7. **View:** **Switch to PDF**, scroll to the area that changed, take a screenshot (zoom in on
   the changed area).
8. **Measure** positions from the PDF's text layer. Adjust the pattern to the words you care about:

   ```js
   [...document.querySelectorAll('.textLayer span')]
     .filter(s => /^(Heading|Name|Title)/.test(s.textContent.trim()))
     .map(s => { const r = s.getBoundingClientRect();
       return { text: s.textContent.trim(), left: r.left, right: r.right,
                width: r.width, centre: (r.left + r.right) / 2 }; })
   ```

   Pixels to points: **pt = px ÷ (zoom × 96 ÷ 72)**. At 157% zoom, 1pt ≈ 2.09px.
9. **Switch to editor** for the next change, and repeat from step 4.
10. **Finish:** copy the whole file back to version control, commit, and record what was measured.

## Route B: local compile (headless)

Not yet tested in this repo.

```bash
tectonic path/to/document.tex
```

```bash
pdftoppm -png -r 150 path/to/document.pdf preview
```

- `tectonic` is a single binary that downloads the packages a document needs on first run. A full
  TeX Live install with `latexmk -pdf` works too.
- `pdftoppm` (from Poppler) renders each page to a PNG for visual review. `pdfinfo` shows the page
  count; `pdftotext -bbox` gives word positions for measuring, like step 8 above.
- Do not commit generated PDFs or PNGs unless asked.

## Visual checklist

| Check | Pass when |
|---|---|
| Compiles | 0 errors, 0 warnings |
| Page count | As intended (for example, a one-page resume shows "1 / 1") |
| Alignment | Items meant to share an edge or a centre match within 1px at the review zoom |
| Fit | Nothing runs past a column or off the bottom of the page |
| Spacing | Gaps meant to be equal measure equal |
| Links | Every `\href` link and icon is clickable in the PDF |
| Text | No unwanted line breaks inside names or titles; no overfull boxes in the log |

## Common layout fixes

| Problem | Cause | Fix |
|---|---|---|
| An item is off-centre by a fixed amount | A negative `\hspace*` inside a centred `\makebox` moves the centre by only half its value | Centre each item in the same box width, with no manual offsets |
| Text starts slightly right of its column | A space after `}` (for example `\color{white} Text`) or a leading `\hspace` | Remove the stray space or indent |
| Uneven gaps around a rule | Line skip and the descender depth of the line above | `\nointerlineskip` plus a fixed `\vspace`; `\raisebox{0pt}[\height][0pt]{...}` drops the depth |
| A subtitle is wider or narrower than the heading above it | Letter spacing (`\textls[n]`) or font size | Measure both widths, then adjust the size first and the letter spacing second |
