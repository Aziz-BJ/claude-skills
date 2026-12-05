---
name: "ib-learning-notes"
description: "Build complete, syllabus-traceable IB Diploma learning guides (any subject, SL/HL) as compact, table-first PDFs in the user's IGCSE-notes style: short definitions, comparison tables, minimal prose. Use for IB study notes, topic guides, chapter summaries."
---

# IB Learning Notes

## Purpose
Produce learning guides for **any IB Diploma subject** that earn **every available mark** while staying **compact and scannable**. The reader is learning the topic for the first time, usually alongside several other subjects, and is overwhelmed by long explanations.

Two rules, in this order:
1. **Complete:** every assessable syllabus statement is covered, in the wording and depth the mark scheme rewards.
2. **Compact:** say each thing once, in the smallest block that carries it (a table row, a code block, a one-line definition). **Cut words, never assessable content.**

**Reference style = the user's own IGCSE guides** (Cambridge Computer Science Ch8 "Programming", Business Studies Units 2-4). Match their feel: a one- or two-sentence intro, then tables and code blocks, a callout only where it earns its place, and a "What you must know" summary at the end. For scale: a whole IGCSE chapter of 13 sections is ~10 pages / ~1,800 words; a whole Business unit is ~12 pages / ~4,000 words; that is roughly **150-300 words per page**. The IB version is the same style **adapted to IB** (IB definitions and command terms, HL tags, evaluation tables for AO3), not a longer document.

Default deliverable: a **PDF** (never ask). Only deliver a .docx as well if the user asks. Name files `IB_<Subject>_<Level>_Learning_Guide_<Topics>.pdf` (e.g. `IB_Economics_HL_Learning_Guide_1.1-1.2.pdf`).

---

## Step 1: Intake (before writing anything)
Establish, from the conversation and any attachments:
1. **Subject, level (SL / HL), and first-assessment year of the guide** (syllabuses change; e.g. Economics first assessment 2022, Biology 2025). Never mix editions.
2. **Which topics/sections** this guide covers.
3. **Source material**: attached syllabus/subject-guide pages, textbook-platform pages, the user's notes, or nothing.

If a source is attached, read **all** of it (PDFs in ranges of at most 20 pages). If no syllabus text is provided, search the web for the official subject guide, say which edition you used, and tell the user the official guide may only be available through their school's programme resource centre. If you cannot find the syllabus statements, say so and ask rather than guessing.

Ask **one short question** only when the answer changes what you build. Otherwise state your assumption in one line and proceed.

---

## Step 2: Build the coverage checklist FIRST (internal working list)
1. Extract every syllabus statement for the requested topics: each bullet, "students should be able to" item, listed term, formula, required example/case, diagram, calculation and practical.
2. Keep the **command term** each statement carries (Define, Outline, Describe, Explain, Distinguish, Compare, Discuss, Evaluate, Calculate, Construct, Trace, Draw, Annotate, Justify...). The verb sets the depth required.
3. Tag **SL** (everything) and **HL only**. Never drop HL-only content at HL; mark it `[HL]` in the heading or row.
4. Keep it as a Python list with a few **keywords per item**. After building, **audit** the PDF text against it. Every item must be present. Fix gaps before sending.
5. If working from notes rather than syllabus text, build the list from those notes plus your subject knowledge, and **flag anything added beyond their notes** or unconfirmed against the current syllabus.

The checklist is a working tool. **Do not print a coverage map in the PDF** unless the user asks.

---

## Step 3: Turn the source into compact notes

### 3a. Sources are padded: extract, do not transcribe
Textbook-platform resources (Kognity-style: "Engage", "Prior learning", guiding/inquiry questions, "Activity", "Interactive", "Reflect", "Making connections", "Theory of knowledge", "IA Toolbox", key-term gap-fills, "3 questions") repeat a few facts across many paragraphs. **Keep the facts, drop the wrapper.**

| Keep (fold into tables/blocks) | Drop by default |
|---|---|
| Definitions, mechanisms, rules, formulas, named cases with figures | Hook stories, "Engage" scenarios, prior-learning links |
| Code/pseudocode, one minimal example per concept | Guiding/inquiry questions, "Reflect" prompts |
| Comparison points, advantages/limitations, trade-offs | Activities, interactives, gap-fills, quizzes **and their answers** |
| Real exam traps (misconceptions) | ToK prompts, IA toolbox, "making connections" essays |
| A single compact trace/worked example where the verb is Trace/Calculate/Construct | Model answers, solutions to textbook tasks, self-check questions |

Only include the "Drop" items if the user asks (for example "add IA tips" or "add practice questions"). If a dropped block holds an assessable fact (a cross-topic link the syllabus names, a trace result), put that fact in one table cell.

### 3b. Compression rules (apply to every block)
- **Definitions:** IB wording first, then at most one short "how to think about it" clause (an analogy of up to ~12 words). Cell length up to ~25 words.
- **One idea per table row.** Sentences up to ~20 words. No paragraph longer than 2 sentences. If you are about to write a third sentence, make it a table row.
- **Prefer, in order:** term table > comparison/process table > code block > `->` chain > bullets > prose.
- **Do not explain in prose what a table row can state.** Do not restate a table underneath it.
- **Callouts:** at most **one per sub-section** (about one per page), never two in a row, never as a restatement. Use `exam_tip` (a specific marks-earner or question type), `dont_confuse` (a real misconception pair), or a short analogy. No "key insight", ToK, IA or "making connections" boxes by default.
- **Worked examples/traces:** only for calculation, trace or construct objectives. One per concept, as a small table or code block. Show working, not narration.
- **Code (computer science):** one minimal snippet per concept (about 10 lines or fewer) with terse comments. Use the language(s) the syllabus or source uses (e.g. Java and Python together via `code_pair`). Use `code_block` for pseudocode.
- **Evaluate/Discuss content:** a `pros_cons` table (or a 3-4 row comparison table), not paragraphs.
- **No filler:** no motivation, no recap, no "in this section you will".

### 3c. IB adaptation (what stays even though the guide is compact)
- **IB's own definitions and terminology**, with exact mark-scheme keywords in `**bold**`. British/International spelling.
- **Depth per command term** (this decides how much goes in each table):
  - *Define / State*: exact wording, one line.
  - *Outline / Describe*: key features, sequence, numbers.
  - *Explain*: cause -> mechanism -> consequence chain with the "why" explicit.
  - *Distinguish / Compare*: table, one row per criterion; "compare" needs similarities AND differences.
  - *Discuss / Evaluate / To what extent / Justify*: both sides plus a judgement (strengths, limitations, assumptions, short vs long run, stakeholders, magnitude, likelihood, alternatives).
  - *Calculate*: formula, units, one worked example, common arithmetic trap.
  - *Construct / Trace* (CS, maths): the minimal working code or table with values at each step.
  - *Draw / Annotate / Sketch*: labelled diagram (see Diagrams).
- **One `command_terms` box per topic** (3 lines at most), placed in the intro, saying how the topic is examined (e.g. "Explain: cause -> mechanism -> consequence; Evaluate: both sides + judgement").
- **Syllabus numbers in every heading** so the guide stays traceable. Tag `[HL]`.
- **Per subject family (apply the relevant extras, in table form):**
  - **Sciences:** formulas with symbols/units/sig figs; data-booklet items flagged; processes as stepwise chains; structure/function tables; required practicals and uncertainty points.
  - **Mathematics:** definition/theorem rows, method steps, one worked example with full working, GDC vs analytical (AI), mark types (M, A, R), common errors.
  - **Individuals and societies:** key terms, models/diagrams, **named case studies with dates/figures**, evaluation tables, theories with researchers (Psychology), perspectives (History/Global Politics), how it is tested (Paper 1/2/3, data response, extended response).
  - **Computer science:** data types, constructs and algorithms as term table + code; Big O and trade-offs as tables; trace tables where the verb is trace.
  - **Languages and Literature / Arts / TOK-EE-Core:** terminology and criteria language only; never invent quotations from set works.

### 3d. Facts discipline
- Do not invent statistics, studies, quotations, dates or case details. Use only the user's sources, the syllabus, or well-established knowledge you are sure of. If an example is illustrative, say so.
- If the source contains an error, **correct it and note it in one line** (a `†` in the cell) and mention it in the final message. Do not silently copy the error and do not add a corrections page.

### 3e. Set a budget before writing, then check it
Estimate **3-5 pages per syllabus sub-topic** (a sub-topic = one syllabus heading such as B2.2 Data structures; fewer for small ones). After the PDF is built, check `pdftotext Guide.pdf - | wc -w` and the page count. If the guide averages **above ~300 words per page**, or one sub-topic runs well over budget, cut prose and callouts and fold repeated points into tables, then rebuild. The count is a sanity check on style, not a licence to drop checklist items.

---

## Step 4: Guide structure
Per topic:
1. `h1("<number> - <Topic title>")`, then 1-2 intro lines (scope and how it is examined) and one `command_terms` box.
2. For each syllabus sub-section: `h2("<n.n.n> <title>")`, then the blocks it needs, in this order:
   - a `def_table` (Term | Meaning & how to think about it) for terms and definitions;
   - a `data_table` for comparisons, classifications, steps, formula/case summaries;
   - a `code_block` / `code_pair` (CS) or `formula_box` / `worked_example` (calculation) / diagram;
   - a `pros_cons` table where evaluation can be asked;
   - **at most one** `exam_tip` or `dont_confuse`.
   Use `hl_only` for an HL extension block, or `[HL]` in the heading/row.
3. End each topic with `key_points` (rendered as **WHAT YOU MUST KNOW**): 5-10 one-line bullets, the most testable facts.
4. `page_break()` between topics only. Do not start each sub-section on a new page. Avoid a nearly empty page: tighten or let content flow.
5. **Contents page (every guide with 2 or more topics; default on).** Page 1 = title, one-line purpose and a short key (‡ / † / HL / diagrams). Page 2 = `Contents`: every `h1` (topic, bold green row) and `h2` (sub-section) with its **PDF page number**, in a compact two-block table (entry | page | entry | page). Topics then start on page 3. Build it with the two-pass recipe in Step 5 so page numbers are exact. Single-topic guides skip it unless asked.
6. Optional, only for a multi-topic guide: a one-page "Mark-earning checklist" at the end (definitions, diagrams, formulas to memorise) as a single table. It appears in the contents.

### Diagrams
- Include a diagram only when it is itself examinable or removes a lot of words.
- Default: a purple `diagram_box` giving exact axes, labels, curves, points and what each part means.
- Where the diagram is the answer (economics curves, biology structures, physics ray/force diagrams, chemistry energy profiles, maths graphs, stack/queue, call stack), **draw it** with matplotlib: clean labelled axes, brand green (#1A7F5A), white background, `dpi=200`, saved as PNG, embedded with `Doc.image(path, width_in, caption)`. Keep figures small (about 3.2-4.5 inches wide).
- Never draw a diagram you are not sure is correct. Check axis labels, curve directions and annotations against the source.

---

## Step 5: Build, convert, check, deliver
```bash
python3 build_guide.py            # writes .docx via ib_notes.py (below)
soffice --headless --convert-to pdf Guide.docx
pdftoppm -r 40 -png Guide.pdf sm  # make a contact sheet and view it
pdftoppm -r 70 -png -f N -l N Guide.pdf pg   # zoom into any suspicious page
pdftotext Guide.pdf - | wc -w     # density check (Step 3e)
```
1. Write the library below to `ib_notes.py` once, then a `build_guide.py` that imports it and builds the content with `Doc`. For a multi-topic guide, wrap the build in a `build_doc()` function and use the contents recipe below.
2. Convert with LibreOffice. Rasterise and **look at the pages**: tables not clipped, callouts intact, no orphaned headings, no mostly-blank pages, symbols render (use real Unicode: subscripts ₂, superscripts ², Δ, →; avoid emoji).
3. Run the **coverage audit** against the checklist, and the **density check**. Add anything missing, cut anything bloated, rebuild.
4. Send the PDF. Final message: 2-3 lines on what is covered, source errors corrected or content added beyond the user's sources, and any edition/syllabus caveat. No recap of steps.

If Python XML is built from strings, **escape `&`, `<`, `>`** (the library does this).

### Contents page recipe (two-pass build)
Page numbers must come from the real PDF, so build twice: (1) build without contents and record the page count; (2) build with a contents table of placeholder numbers (same row count, so layout is identical), convert, read each page's text and find the page where each heading first appears (searching only after the contents pages); (3) rebuild with the real numbers and assert the page count did not change. Keep the intro (page 1) ending in a `page_break()`; the contents go right after it and are followed by another `page_break()`.
```python
import re, subprocess
from ib_notes import *
from ib_notes import _tbl, _tc

def headings(d):                      # [(level, text)] for every h1/h2; index 0 = guide title (skipped in contents)
    out = []
    for x in d.parts:
        m = re.search(r'<w:outlineLvl w:val="([01])"/>', x)
        if m and x.startswith('<w:p>'):
            t = ''.join(re.findall(r'<w:t[^>]*>([^<]*)</w:t>', x)).replace('&amp;', '&').replace('&lt;', '<').replace('&gt;', '>')
            out.append((int(m.group(1)), t))
    return out

def toc_xml(heads, pages):            # pages = {heading_index: page_number}
    ents = [(l, t, pages.get(i, '')) for i, (l, t) in enumerate(heads) if i > 0]
    half = (len(ents) + 1) // 2; L, R = ents[:half], ents[half:]; W = [3900, 780, 3900, 780]; rows = ''
    def cells(e, wt, wp):
        if not e: return _tc('', wt, 'FFFFFF') + _tc('', wp, 'FFFFFF')
        l, t, pg = e; b = (l == 0); fill = 'E8F5EE' if b else 'FFFFFF'; col = '1A7F5A' if b else '333333'
        return _tc(t, wt, fill, b, col, 19) + _tc(str(pg), wp, fill, b, col, 19)
    for i in range(half):
        rows += '<w:tr><w:trPr><w:cantSplit/></w:trPr>' + cells(L[i], W[0], W[1]) + cells(R[i] if i < len(R) else None, W[2], W[3]) + '</w:tr>'
    return [h1('Contents'), _tbl(W, rows)]

def convert(d, name):
    d.save(f'out/{name}.docx')
    subprocess.run(['soffice', '--headless', '--convert-to', 'pdf', '--outdir', 'out', f'out/{name}.docx'], capture_output=True)
    return f'out/{name}.pdf'

def pages_text(pdf):
    n = int(re.search(r'Pages:\s+(\d+)', subprocess.run(['pdfinfo', pdf], capture_output=True, text=True).stdout).group(1))
    return [subprocess.run(['pdftotext', '-f', str(i), '-l', str(i), pdf, '-'], capture_output=True, text=True).stdout for i in range(1, n + 1)]

def norm(s): return re.sub(r'\s+', ' ', s).strip().lower()

def with_toc(build_doc, heads, pages):   # build_doc() returns a fresh Doc whose intro ends with page_break()
    d = build_doc(); x = toc_xml(heads, pages)
    i = next(k for k, p in enumerate(d.parts) if 'w:br w:type="page"' in p)
    d.parts[i + 1:i + 1] = x + [page_break()]
    return d

def build_with_contents(build_doc, out_name='Guide'):
    d0 = build_doc(); heads = headings(d0)
    n0 = len(pages_text(convert(d0, 'g0')))                       # pass 1: no contents
    txt = pages_text(convert(with_toc(build_doc, heads, {}), 'g1'))  # pass 2: placeholder numbers
    cur = 1 + (len(txt) - n0); pages = {}                          # first content page (0-based)
    for i, (l, t) in enumerate(heads):
        if i == 0: continue
        key = norm(t)
        for pg in range(cur, len(txt)):
            if any(norm(s) == key or norm(s).startswith(key[:30]) for s in txt[pg].split('\n') if s.strip()):
                pages[i] = pg + 1; cur = pg; break
        else: print('NOT FOUND', t)
    pdf = convert(with_toc(build_doc, heads, pages), out_name)    # pass 3: real numbers
    assert len(pages_text(pdf)) == len(txt), 'page count shifted'
    return pdf
```
Check the contents page by eye (no clipped rows, numbers match three spot-checked pages). If a long heading wraps in two lines, that is fine; if the table spills onto a second page, shorten headings or reduce the font size to 18 half-points.

---

## Format spec (house style)
A4, margins 1080 twips (0.75 in), Calibri (Carlito fallback), body 11 pt `333333`, H1 18 pt and H2 13 pt in green `1A7F5A`, H1 with a green bottom border. Tables: green header row (white bold text), alternating `FFFFFF`/`F5FAF7` rows, `CCCCCC` borders, usable width 9360 twips. Term column bold green. Code blocks: dark `1B2631` fill, `00FF7F` Courier New text. Callout colours: Exam Tip `FFF8E1`/`7A5500`, Don't Confuse `FDF0F0`/`7A1A1A`, Key Insight `E8F0F8`/`1F5C99`, What You Must Know `E8F5EE`/`1A7F5A`, Diagram `F3EEF9`/`5B2D8E`, Command Terms `EEF7F7`/`0E6666`, Worked Example `F2F2F2`/`404040`, Formulas `FFF3E6`/`8A4B00`, Case `FBF0F7`/`7A1F5C`, Evaluation `FFF0EB`/`8A2E10`, HL Only `EDE7F6`/`4527A0`.

Column width quick reference (sum 9360): 2-col def 2700+6660; equal 4680x2; 3-col 3120x3; 4-col 2340x4; narrow/wide 2000+7360; 3-col 2000+3680+3680.

---

## Library: `ib_notes.py` (tested; write verbatim)
Helpers: `h1 h2 h3 body bullets spacer page_break def_table data_table pros_cons code_block code_pair exam_tip dont_confuse key_insight key_points diagram_box command_terms worked_example formula_box case_study evaluation hl_only self_check` and class `Doc(footer_text)` with `.add(*xml)`, `.image(path, width_in, caption)`, `.save(out)`.

Notes: text fields support `**bold**` and `` `inline code` ``; never use single `*` for emphasis (it prints literally). `def_table(rows, widths, headers)` has a green header row by default (`headers=None` removes it). Table cells accept newlines and `- ` bullet lines; `bullets()` treats items starting with `>` as sub-bullets. `pros_cons(rows, left, right)` takes `(pro, con)` pairs. `code_pair` goes side by side only if every line is 44 characters or fewer, otherwise stacks. **`Doc.add` inserts spacers around tables automatically, so do not add `spacer()` yourself.** `key_points` is labelled WHAT YOU MUST KNOW. `evaluation`, `case_study`, `key_insight`, `self_check` exist but are used only when the guide needs them (see Step 3b).

```python
"""ib_notes.py - minimal OpenXML builder for IB learning guides (no python-docx)."""
import os, zipfile, re, struct

W_NS = ('xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main" '
        'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
        'xmlns:wp="http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing" '
        'xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" '
        'xmlns:pic="http://schemas.openxmlformats.org/drawingml/2006/picture"')
GREEN = '1A7F5A'
FONT = '<w:rFonts w:ascii="Calibri" w:hAnsi="Calibri" w:cs="Calibri"/>'


def esc(s):
    return str(s).replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')


CODE_FONT = '<w:rFonts w:ascii="Courier New" w:hAnsi="Courier New" w:cs="Courier New"/>'


def runs(text, color='333333', sz=22, bold=False, italic=False):
    """Text -> runs. **double asterisks** = bold (mark-scheme keywords); `backticks` = inline code."""
    out, b, c = '', False, False
    for part in re.split(r'(\*\*|`)', str(text)):
        if part == '**':
            b = not b
            continue
        if part == '`':
            c = not c
            continue
        if part == '':
            continue
        bb = '<w:b/>' if (bold or b) else ''
        it = '<w:i/>' if italic else ''
        font, size = (CODE_FONT, max(sz - 2, 14)) if c else (FONT, sz)
        out += (f'<w:r><w:rPr>{font}{bb}{it}<w:color w:val="{color}"/><w:sz w:val="{size}"/></w:rPr>'
                f'<w:t xml:space="preserve">{esc(part)}</w:t></w:r>')
    return out


def p(text, color='333333', sz=22, bold=False, italic=False, before=40, after=40, indent=None, keep=False, extra=''):
    ind = f'<w:ind w:left="{indent[0]}" w:hanging="{indent[1]}"/>' if indent else ''
    kn = '<w:keepNext/>' if keep else ''
    return (f'<w:p><w:pPr>{kn}<w:spacing w:before="{before}" w:after="{after}"/>{ind}{extra}</w:pPr>'
            f'{runs(text, color, sz, bold, italic)}</w:p>')


def h1(text):
    return (f'<w:p><w:pPr><w:keepNext/><w:pBdr><w:bottom w:val="single" w:sz="12" w:space="4" w:color="{GREEN}"/></w:pBdr>'
            f'<w:spacing w:before="240" w:after="120"/><w:outlineLvl w:val="0"/></w:pPr>{runs(text, GREEN, 36, True)}</w:p>')


def h2(text):
    return (f'<w:p><w:pPr><w:keepNext/><w:spacing w:before="160" w:after="60"/><w:outlineLvl w:val="1"/></w:pPr>'
            f'{runs(text, GREEN, 26, True)}</w:p>')


def h3(text):
    return (f'<w:p><w:pPr><w:keepNext/><w:spacing w:before="100" w:after="40"/></w:pPr>{runs(text, "333333", 23, True)}</w:p>')


def body(text, **kw):
    return p(text, **kw)


def bullets(items, color='333333'):
    """Bullet list. Prefix an item with '>' for a sub-bullet."""
    x = ''
    for it in items:
        sub = it.startswith('>')
        t = it[1:].strip() if sub else it
        mark = '–' if sub else '•'
        x += p(f'{mark}\t{t}', color=color, before=20, after=20,
               indent=(720, 280) if sub else (360, 280),
               extra='<w:tabs><w:tab w:val="left" w:pos="%d"/></w:tabs>' % (720 if sub else 360))
    return x


def spacer():
    return '<w:p><w:pPr><w:spacing w:before="0" w:after="60"/></w:pPr></w:p>'


def page_break():
    return '<w:p><w:r><w:br w:type="page"/></w:r></w:p>'


def _tc(text, width, fill, bold=False, color='333333', sz=22):
    cell_paras = ''
    for line in str(text).split('\n'):
        if line.startswith('- '):
            cell_paras += (f'<w:p><w:pPr><w:spacing w:before="10" w:after="10"/><w:ind w:left="220" w:hanging="220"/></w:pPr>'
                           f'{runs(chr(8226) + " " + line[2:], color, sz, bold)}</w:p>')
        else:
            cell_paras += f'<w:p><w:pPr><w:spacing w:before="10" w:after="10"/></w:pPr>{runs(line, color, sz, bold)}</w:p>'
    return (f'<w:tc><w:tcPr><w:tcW w:w="{width}" w:type="dxa"/><w:shd w:val="clear" w:color="auto" w:fill="{fill}"/>'
            '<w:tcMar><w:top w:w="70" w:type="dxa"/><w:left w:w="110" w:type="dxa"/><w:bottom w:w="70" w:type="dxa"/>'
            f'<w:right w:w="110" w:type="dxa"/></w:tcMar></w:tcPr>{cell_paras}</w:tc>')


def _tbl(widths, rows_xml):
    grid = ''.join(f'<w:gridCol w:w="{w}"/>' for w in widths)
    bd = ''.join(f'<w:{s} w:val="single" w:sz="4" w:space="0" w:color="CCCCCC"/>'
                 for s in ['top', 'left', 'bottom', 'right', 'insideH', 'insideV'])
    return (f'<w:tbl><w:tblPr><w:tblW w:w="{sum(widths)}" w:type="dxa"/><w:tblLayout w:type="fixed"/>'
            f'<w:tblBorders>{bd}</w:tblBorders></w:tblPr><w:tblGrid>{grid}</w:tblGrid>{rows_xml}</w:tbl>')


def def_table(rows, widths=(2700, 6660), headers=('Term', 'Meaning & how to think about it')):
    """Term -> definition with a green header row (pass headers=None for no header). Cells accept **bold**,
    newlines and '- ' bullet lines."""
    x = ''
    if headers:
        x += ('<w:tr><w:trPr><w:cantSplit/><w:tblHeader/></w:trPr>' + _tc(headers[0], widths[0], GREEN, True, 'FFFFFF') +
              _tc(headers[1], widths[1], GREEN, True, 'FFFFFF') + '</w:tr>')
    for i, (a, b) in enumerate(rows):
        fill = 'FFFFFF' if i % 2 == 0 else 'F5FAF7'
        x += f'<w:tr><w:trPr><w:cantSplit/></w:trPr>{_tc(a, widths[0], fill, True, GREEN)}{_tc(b, widths[1], fill)}</w:tr>'
    return _tbl(list(widths), x)


def data_table(headers, rows, widths, first_col_bold=True):
    hdr = ('<w:tr><w:trPr><w:cantSplit/><w:tblHeader/></w:trPr>' +
           ''.join(_tc(h, w, GREEN, True, 'FFFFFF') for h, w in zip(headers, widths)) + '</w:tr>')
    x = ''
    for i, r in enumerate(rows):
        fill = 'FFFFFF' if i % 2 == 0 else 'F5FAF7'
        x += ('<w:tr><w:trPr><w:cantSplit/></w:trPr>' +
              ''.join(_tc(c, w, fill, bold=(first_col_bold and j == 0)) for j, (c, w) in enumerate(zip(r, widths))) + '</w:tr>')
    return _tbl(list(widths), hdr + x)


def callout(label, lines, fill, color, bullet=False):
    paras = ''
    for l in lines:
        paras += p(('• ' if bullet else '') + l, color=color, before=30, after=30,
                   indent=(240, 240) if bullet else None)
    bd = ''.join(f'<w:{s} w:val="single" w:sz="4" w:space="0" w:color="{color}"/>' for s in ['top', 'left', 'bottom', 'right'])
    return (f'<w:tbl><w:tblPr><w:tblW w:w="9360" w:type="dxa"/><w:tblLayout w:type="fixed"/><w:tblBorders>{bd}</w:tblBorders></w:tblPr>'
            '<w:tblGrid><w:gridCol w:w="9360"/></w:tblGrid><w:tr><w:trPr><w:cantSplit/></w:trPr>'
            f'<w:tc><w:tcPr><w:tcW w:w="9360" w:type="dxa"/><w:shd w:val="clear" w:color="auto" w:fill="{fill}"/>'
            '<w:tcMar><w:top w:w="90" w:type="dxa"/><w:left w:w="150" w:type="dxa"/><w:bottom w:w="90" w:type="dxa"/>'
            f'<w:right w:w="150" w:type="dxa"/></w:tcMar></w:tcPr>{p(label, color=color, bold=True, before=30, after=30)}{paras}</w:tc></w:tr></w:tbl>')


def exam_tip(l):        return callout('EXAM TIP', l, 'FFF8E1', '7A5500')
def dont_confuse(l):    return callout("DON'T CONFUSE", l, 'FDF0F0', '7A1A1A')
def key_insight(l):     return callout('KEY INSIGHT', l, 'E8F0F8', '1F5C99')
def key_points(l):      return callout('WHAT YOU MUST KNOW', l, 'E8F5EE', GREEN, bullet=True)
def diagram_box(t, l):  return callout('DIAGRAM: ' + t, l, 'F3EEF9', '5B2D8E')
def command_terms(l):   return callout('COMMAND TERMS: what the examiner wants', l, 'EEF7F7', '0E6666', bullet=True)
def worked_example(l):  return callout('WORKED EXAMPLE', l, 'F2F2F2', '404040')
def formula_box(l):     return callout('FORMULAS', l, 'FFF3E6', '8A4B00')
def case_study(t, l):   return callout('CASE / EXAMPLE: ' + t, l, 'FBF0F7', '7A1F5C')
def evaluation(l):      return callout('EVALUATION POINTS (AO3)', l, 'FFF0EB', '8A2E10', bullet=True)
def hl_only(l):         return callout('HL ONLY', l, 'EDE7F6', '4527A0')
def self_check(l):      return callout('SELF-CHECK (cover the page and answer)', l, 'EAF4EA', '2E6B2E', bullet=True)


def pros_cons(rows, left='Advantages', right='Disadvantages'):
    """Two-column advantages/disadvantages (or strengths/limitations) table. rows = [(pro, con), ...]."""
    hdr = ('<w:tr><w:trPr><w:cantSplit/><w:tblHeader/></w:trPr>' + _tc(left, 4680, '2E7D32', True, 'FFFFFF') +
           _tc(right, 4680, 'C62828', True, 'FFFFFF') + '</w:tr>')
    x = ''.join('<w:tr><w:trPr><w:cantSplit/></w:trPr>' + _tc(a, 4680, 'EEF7EE') + _tc(b, 4680, 'FDEEEE') + '</w:tr>'
                for a, b in rows)
    return _tbl([4680, 4680], hdr + x)


def _code_cell(lines, width, label=None, sz=18):
    def line(t, color='00FF7F', size=sz, bold=False):
        b = '<w:b/>' if bold else ''
        return (f'<w:p><w:pPr><w:spacing w:before="0" w:after="0"/></w:pPr><w:r><w:rPr>{CODE_FONT}{b}'
                f'<w:color w:val="{color}"/><w:sz w:val="{size}"/></w:rPr><w:t xml:space="preserve">{esc(t if t else " ")}</w:t></w:r></w:p>')
    paras = (line(label, '8FB8C9', 16, True) if label else '') + ''.join(line(l) for l in lines)
    return (f'<w:tc><w:tcPr><w:tcW w:w="{width}" w:type="dxa"/><w:shd w:val="clear" w:color="auto" w:fill="1B2631"/>'
            '<w:tcMar><w:top w:w="80" w:type="dxa"/><w:left w:w="150" w:type="dxa"/><w:bottom w:w="80" w:type="dxa"/>'
            f'<w:right w:w="150" w:type="dxa"/></w:tcMar></w:tcPr>{paras}</w:tc>')


def _code_tbl(cells, widths):
    bd = ''.join(f'<w:{s} w:val="single" w:sz="4" w:space="0" w:color="00695C"/>' for s in ['top', 'left', 'bottom', 'right', 'insideV'])
    grid = ''.join(f'<w:gridCol w:w="{w}"/>' for w in widths)
    return (f'<w:tbl><w:tblPr><w:tblW w:w="{sum(widths)}" w:type="dxa"/><w:tblLayout w:type="fixed"/>'
            f'<w:tblBorders>{bd}</w:tblBorders></w:tblPr><w:tblGrid>{grid}</w:tblGrid><w:tr>{cells}</w:tr></w:tbl>')


def code_block(lines, label=None):
    """Dark monospace block for code/pseudocode. lines = list of strings (indent with spaces)."""
    return _code_tbl(_code_cell(lines, 9360, label), [9360])


def code_pair(java, python, labels=('Java', 'Python')):
    """Two languages side by side if every line fits (<= 44 chars), else stacked. Keep snippets minimal."""
    if max(len(x) for x in java + python) <= 44:
        return _code_tbl(_code_cell(java, 4680, labels[0], 16) + _code_cell(python, 4680, labels[1], 16), [4680, 4680])
    return code_block(java, labels[0]) + spacer() + code_block(python, labels[1])


def _png_size(path):
    with open(path, 'rb') as f:
        d = f.read(24)
    return struct.unpack('>II', d[16:24])


class Doc:
    def __init__(self, footer_text='IB Learning Guide'):
        self.parts, self.images, self.footer_text = [], [], footer_text

    def add(self, *xml):
        """Append parts. A spacer is inserted automatically after every table and before a table that follows
        body text or bullets, so adjacent tables never merge. Do NOT add spacer() yourself."""
        for x in xml:
            if (x.startswith('<w:tbl>') and self.parts and self.parts[-1].startswith('<w:p>')
                    and '<w:keepNext/>' not in self.parts[-1] and 'w:spacing w:before="0" w:after="60"' not in self.parts[-1]):
                self.parts.append(spacer())
            self.parts.append(x)
            if x.startswith('<w:tbl>'):
                self.parts.append(spacer())

    def image(self, path, width_in=5.5, caption=None):
        """Embed a PNG (e.g. a matplotlib diagram) centred in the flow."""
        self.images.append(path)
        rid, n = f'rIdImg{len(self.images)}', len(self.images)
        w, h = _png_size(path)
        cx = int(width_in * 914400)
        cy = int(cx * h / w)
        self.parts.append(
            f'<w:p><w:pPr><w:keepNext/><w:jc w:val="center"/><w:spacing w:before="60" w:after="40"/></w:pPr><w:r><w:drawing>'
            f'<wp:inline distT="0" distB="0" distL="0" distR="0"><wp:extent cx="{cx}" cy="{cy}"/>'
            f'<wp:docPr id="{n}" name="Diagram {n}"/><a:graphic><a:graphicData uri="http://schemas.openxmlformats.org/drawingml/2006/picture">'
            f'<pic:pic><pic:nvPicPr><pic:cNvPr id="{n}" name="d{n}.png"/><pic:cNvPicPr/></pic:nvPicPr>'
            f'<pic:blipFill><a:blip r:embed="{rid}"/><a:stretch><a:fillRect/></a:stretch></pic:blipFill>'
            f'<pic:spPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="{cx}" cy="{cy}"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></pic:spPr>'
            '</pic:pic></a:graphicData></a:graphic></wp:inline></w:drawing></w:r></w:p>')
        if caption:
            self.parts.append(f'<w:p><w:pPr><w:jc w:val="center"/><w:spacing w:before="0" w:after="80"/></w:pPr>'
                              f'{runs(caption, "666666", 19, italic=True)}</w:p>')

    def save(self, out):
        footer = (f'<?xml version="1.0" encoding="UTF-8" standalone="yes"?><w:ftr {W_NS}><w:p><w:pPr><w:jc w:val="right"/></w:pPr>'
                  f'{runs(self.footer_text + "   |   page ", "888888", 18)}'
                  '<w:r><w:fldChar w:fldCharType="begin"/></w:r><w:r><w:instrText xml:space="preserve"> PAGE </w:instrText></w:r>'
                  '<w:r><w:fldChar w:fldCharType="end"/></w:r></w:p></w:ftr>')
        doc = (f'<?xml version="1.0" encoding="UTF-8" standalone="yes"?><w:document {W_NS}><w:body>' + '\n'.join(self.parts) +
               '<w:sectPr><w:footerReference w:type="default" r:id="rIdFtr"/><w:pgSz w:w="11906" w:h="16838"/>'
               '<w:pgMar w:top="1080" w:right="1080" w:bottom="1080" w:left="1080" w:header="708" w:footer="500" w:gutter="0"/></w:sectPr></w:body></w:document>')
        rels = ('<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
                '<Relationship Id="rIdFtr" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/footer" Target="footer1.xml"/>')
        for i, _ in enumerate(self.images, 1):
            rels += (f'<Relationship Id="rIdImg{i}" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/image" '
                     f'Target="media/img{i}.png"/>')
        rels += '</Relationships>'
        ct = ('<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">'
              '<Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/>'
              '<Default Extension="xml" ContentType="application/xml"/><Default Extension="png" ContentType="image/png"/>'
              '<Override PartName="/word/document.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.document.main+xml"/>'
              '<Override PartName="/word/footer1.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.footer+xml"/></Types>')
        root = ('<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
                '<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="word/document.xml"/></Relationships>')
        os.makedirs(os.path.dirname(os.path.abspath(out)), exist_ok=True)
        with zipfile.ZipFile(out, 'w', zipfile.ZIP_DEFLATED) as z:
            z.writestr('[Content_Types].xml', ct)
            z.writestr('_rels/.rels', root)
            z.writestr('word/document.xml', doc)
            z.writestr('word/footer1.xml', footer)
            z.writestr('word/_rels/document.xml.rels', rels)
            for i, path in enumerate(self.images, 1):
                z.write(path, f'word/media/img{i}.png')
        return out
```

Minimal usage:
```python
import sys; sys.path.insert(0, '.')
from ib_notes import *
d = Doc('IB Computer Science HL | B2.2')
d.add(h1('B2.2 - Data structures'),
      body('Stacks and queues control the order items leave. Examined with Explain / Describe / Construct.'),
      h2('B2.2.3 Stacks (LIFO)'),
      def_table([('Stack', 'Linear structure, **last in, first out (LIFO)**. Think: pile of plates.'),
                 ('push / pop', '**push** adds to the top; **pop** removes and returns the top.')]),
      code_pair(['s.push("Shoes");', 's.pop();'], ['s.append("Shoes")', 's.pop()']),
      exam_tip(['Undo = stack: name the operation (undo **pops**, hover label **peeks**).']),
      key_points(['Stack = LIFO; push, pop, peek, isEmpty are O(1).']))
d.save('out/Guide.docx')
```

---

## Example: verbose source -> target
**Source:** several paragraphs defining a stack, a cafeteria analogy, then four operations each followed by a "for example" sentence, then more prose on performance.

**Target:** a `def_table` with rows `Stack | Linear structure, **last in, first out (LIFO)**: only the top item is accessible. Think: pile of plates.` / `push | Adds an item to the **top**.` / `pop | **Removes and returns** the top item.` / `peek | Returns the top item **without removing** it.` / `isEmpty | Returns true/false; check **before** pop.` plus one `code_pair`, one line stating O(1), and, if earned, one `exam_tip`. (A full worked version of stacks and queues is about 370 words over 2 pages including a diagram.)

---

## Quality bar (check before sending)
- Every checklist item is covered; HL-only items present and tagged; nothing invented; source errors corrected in one line.
- IB definitions and command-term-aligned depth; evaluation tables wherever "discuss/evaluate" can be asked.
- **Compact:** average about 150-300 words per page; no activities/answers/ToK/IA/self-check unless requested; at most one callout per sub-section; no paragraph over 2 sentences.
- Every required diagram/formula/case/code example present and correct.
- Multi-topic guide has a contents page (headings with correct page numbers) right after the title page.
- PDF visually checked (tables, callouts, code blocks, diagrams, page breaks, symbols).
- Final message short: scope, flags, caveats.
