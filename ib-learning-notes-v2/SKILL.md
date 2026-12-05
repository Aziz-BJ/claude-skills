---
name: "ib-learning-notes-v2"
description: "Build complete, syllabus-traceable IB Diploma LEARNING guides (any subject, SL/HL) for students who know little or nothing about the topic. Teaches first (intuition, concept, IB wording, worked example), then tests. Outputs dense PDFs. Use for IB study notes, topic guides, first-time learning of a topic."
---

# IB Learning Notes v2 (learn-first edition)

## Purpose
Produce guides for **any IB Diploma subject** that teach a topic **from zero** and still earn **every available mark**. The reader has not met the topic before, is usually studying several subjects at once, and needs to *understand* it, then be able to reproduce it in exam wording.

Two promises, in this order:
1. **A beginner can follow it.** Nothing is used before it is explained. Plain language comes first, IB wording second.
2. **Nothing assessable is missing.** Every assessable statement in the syllabus is covered, in the wording and depth the mark scheme rewards.

Cut waffle, never content, and never cut the explanation that makes the content make sense. Dense does not mean cryptic.

Default deliverable: a **PDF**. Only deliver a .docx as well if asked. Name files `IB_<Subject>_<Level>_Learning_Guide_v2_<Topics>.pdf`.

**Modes** (state which one you are using in one line):
- **Learning mode (default):** the full teaching sequence in Step 4, for first-time learners.
- **Revision mode:** only if the user says they already know the topic. Drop the big-picture, prerequisite and recall blocks; keep definitions, tables, diagrams, evaluation and self-check.

---

## Step 1: Intake (before writing anything)
Establish, from the conversation and attachments:
1. **Subject, level (SL / HL), first-assessment year** of the guide. Never mix editions.
2. **Which topics/sections** are covered.
3. **Source material**: syllabus/subject-guide pages, the user's notes (e.g. Save My Exams PDFs), a textbook, or nothing.
4. **Starting point**: assume zero knowledge unless told otherwise. Note anything the user says they already know.

Read **all** of any attached source (PDFs in page ranges of at most 20). If no syllabus text is provided, search the web for the official subject guide, say which edition you used, and tell the user the official guide may only be on their school's programme resource centre. If you cannot find the syllabus statements, say so and ask rather than guessing.

Ask **one short question** only when the answer changes what you build. Otherwise state your assumption in one line and proceed.

---

## Step 2: Plan before writing (coverage checklist + teaching order)

### 2a. Coverage checklist
1. Extract every syllabus statement for the requested topics: each bullet, "students should be able to" item, term, formula, required example/case, diagram, calculation and practical.
2. Keep the **command term** each statement carries (Define, Outline, Explain, Distinguish, Compare, Discuss, Evaluate, Calculate, Draw, Annotate, Justify...). The verb sets the depth required.
3. Tag items **SL** (everything) and **HL only**. Never drop HL-only content at HL; mark it with `hl_only` or `[HL]`.
4. Keep this as a working list. After drafting, **audit it**: every item maps to a place in the guide.
5. If working from the user's notes instead of syllabus text, build the list from those notes plus your subject knowledge, and **flag anything added beyond their notes** or not confirmed against the current syllabus.

### 2b. Dependency map (new)
For each topic, list the **ideas a beginner needs first** and the order they must be taught in (e.g. "supply needs: scarcity, opportunity cost, then demand, then equilibrium"). Rule: **no term may be used before it has been introduced** in this guide or listed as a prerequisite. Order sub-sections to follow the dependencies, not just the syllabus numbering, but keep the syllabus numbers in headings so it stays traceable.

### 2c. Shared spec (for long guides)
Before drafting a multi-topic guide, fix one **notation and wording sheet**: symbols, units, sign conventions, spelling, and exact IB definitions to reuse. Use it for every section so the guide is consistent. If you use subagents for different topics, give each the same spec.

---

## Step 3: Content rules

### Teach, then test
Every sub-section follows the **teaching sequence** in Step 4. The rule of thumb: *intuition before definition, definition before formula, example before evaluation.*

### Wording
- Use the **IB's own definitions and terminology** wherever they exist, and bold the exact keywords a marker looks for with `**...**`. Present the IB wording **after** the plain-English explanation, labelled as the version to memorise.
- British/International spelling unless the subject convention differs.
- Plain-language explanations are short (1-4 sentences) and concrete. No jargon in the explanation that has not been defined yet.

### Examples (mandatory)
- **Every sub-section has at least one concrete example.** Calculation subjects: a worked example with full working. Other subjects: a named, real example or a small realistic scenario (with figures if known).
- Use an **analogy** only when it genuinely clarifies, and say where it breaks down if it could mislead.
- Real-world cases need dates/figures from sources or well-established knowledge. If illustrative, say so.

### Depth per command term
- *Define / State*: exact wording, one line.
- *Outline / Describe*: key features, sequence, numbers.
- *Explain*: cause -> mechanism -> consequence chains, with the "why" explicit.
- *Distinguish / Compare*: table, one row per criterion; "compare" needs similarities AND differences.
- *Discuss / Evaluate / To what extent / Justify*: both sides plus a judgement, with evaluation points (strengths, limitations, assumptions, short vs long run, stakeholders, magnitude, likelihood, alternatives).
- *Calculate*: formula, units, worked example, common arithmetic traps.
- *Draw / Annotate / Sketch*: a labelled diagram (see Diagrams).

### Per subject family (apply the relevant extras)
- **Sciences:** formulas with symbols, units and sig-fig rules; data-booklet items flagged; processes as stepwise chains; structure/function tables; required practicals, data analysis and uncertainty; common misconceptions.
- **Mathematics (AA, AI):** theorem/definition boxes, method steps, worked examples with full working, GDC vs analytical notes (AI), typical mark types (M, A, R), common errors.
- **Individuals and societies:** key terms, models/diagrams, real-world case studies with dates/figures, evaluation chains, theories with studies/researchers (Psychology), perspectives and historiography (History), HL extensions. Cover how content is tested (Paper 1/2/3, data response, extended response).
- **Languages and Literature:** terminology, text-type conventions, assessment criteria language; never invent quotations from set works.
- **Arts and Design:** terminology, process, assessment criteria.
- **TOK / EE / Core:** knowledge questions, areas of knowledge, command-term and criteria alignment, exemplar structure; not subject content.

### Facts discipline
- Do not invent statistics, studies, quotations, dates or case details. Use only the user's sources, the syllabus, or well-established knowledge you are confident in. If you could not verify a figure, leave it out or flag it.
- Add `exam_tip` / `dont_confuse` only for a real, specific trap or mark-earner.

### Density
No motivational filler, no restating. Within the teaching sequence prefer tables, `->` chains and numbered mechanisms, but **never drop the explanation to save space**. A short intro line per topic.

---

## Step 4: Guide structure

### Per topic
1. `h1("<number> - <Topic title>")` + 1-2 line intro (scope, command terms, papers where it appears).
2. `prereqs([...])`: what the student needs to know first (one line each, with the section/topic where it is taught if in this guide). If a prerequisite is likely missing and short, add a 2-3 line mini-explainer. Omit only if there are none.
3. A **topic map** line: a one-line chain of the sub-sections in teaching order, so the student sees where it is going.
4. For each sub-section `h2("<n.n.n> <title>")`, use the **teaching sequence**:
   1. `big_picture([...])`: what this is and why it matters, in plain English (2-4 lines). No undefined jargon.
   2. Build the idea: `body` / `bullets` / `->` chains, a labelled diagram if one helps, defining each term as it first appears.
   3. `def_table`: the **IB definitions** to memorise (bold keywords).
   4. `worked_example` or `case_study`: at least one, mandatory. For calculations, full working; for others, a named or realistic scenario.
   5. Command-term and exam angle: `command_terms`, `evaluation` where discuss/evaluate can be asked, `exam_tip` / `dont_confuse` / `key_insight` only where earned, `hl_only` for extensions.
   6. Optional `connections([...])`: "builds on X" and "links to Y" (topic numbers), especially where a later topic or a synoptic question reuses this idea.
5. End each topic with:
   - `key_points`: 5-8 most testable facts.
   - `recall_check`: 4-6 **easy recall** questions (define, state, list, label) to confirm the basics landed.
   - `self_check`: 4-6 **exam-style** questions, each with its command term and marks.
   - `answer_key` (on the same page or the next): **short model answers / mark-scheme points** for the recall and self-check questions, so the student can mark themselves. Answers must be correct and in IB wording.
6. `page_break()` between topics. Avoid near-empty pages.
7. Optional at the end of a multi-topic guide: a **one-page mark-earning checklist** (definitions, diagrams, formulas to memorise).

### Diagrams
- Default: a purple `diagram_box` giving exact axes, labels, curves, points and what each part means (a student can sketch from it).
- Where the diagram is itself the answer (economics curves, biology structures, physics ray/force diagrams, chemistry energy profiles, maths graphs), **draw it** with matplotlib: clean, labelled axes, brand green (#1A7F5A) lines, white background, `dpi=200`, PNG, embedded with `Doc.image(path, width_in, caption)`. Keep figures about 3.2-4.5 in wide. Each drawn diagram must still be described in text.
- Never draw a diagram you are not sure is correct. Check axes, curve directions and annotations against the source.

---

## Step 5: Verify, build, check, deliver

### 5a. Verify content before building
- **Re-derive every worked example and calculation independently** (run the arithmetic in code). Fix any mismatch.
- **Check every definition** against the IB wording or the user's source; check every fact/figure against a source or flag it.
- **Check the answer key** against the questions it answers.
- **Check teaching order:** scan for any term used before it is explained and fix the order or add a definition.
- For large guides, do this as a separate pass (or a separate subagent that did not write the content), not as a skim of your own draft.

### 5b. Build and convert
```bash
python3 build_guide.py            # writes .docx via ib_notes.py (below)
soffice --headless --convert-to pdf Guide.docx
pdftoppm -r 40 -png Guide.pdf sm  # then make a contact sheet and view it
pdftoppm -r 70 -png -f N -l N Guide.pdf pg   # zoom into any suspicious page
```
1. Write the library below to `ib_notes.py` once, then a `build_guide.py` that imports it and builds content with `Doc`.
2. Convert with LibreOffice. Rasterise and **look at the pages**: tables not clipped, callouts intact, no orphaned headings, no mostly-blank pages, symbols render (real Unicode: subscripts ₂, superscripts ², Δ, →; avoid emoji).
3. Run the **coverage audit** from Step 2a. Add anything missing and rebuild.
4. Send the PDF. Final message: 2-3 lines on scope, anything flagged as beyond the user's sources, any edition caveat. Do not recap the steps.

If building XML from strings, **escape `&`, `<`, `>`** (the library does this).

---

## Format spec (house style)
A4, margins 1080 twips (0.75 in), Calibri (Carlito fallback), body 11 pt `333333`, H1 18 pt and H2 13 pt in green `1A7F5A`, H1 with a green bottom border. Tables: green header row (white bold text), alternating `FFFFFF`/`F5FAF7` rows, `CCCCCC` borders, usable width 9360 twips. Callout colours: Big Picture `E6F4FA`/`0B5C7A`, Before You Start `F5F5E6`/`5C5C1A`, Exam Tip `FFF8E1`/`7A5500`, Don't Confuse `FDF0F0`/`7A1A1A`, Key Insight `E8F0F8`/`1F5C99`, Key Points `E8F5EE`/`1A7F5A`, Diagram `F3EEF9`/`5B2D8E`, Command Terms `EEF7F7`/`0E6666`, Worked Example `F2F2F2`/`404040`, Formulas `FFF3E6`/`8A4B00`, Case `FBF0F7`/`7A1F5C`, Evaluation `FFF0EB`/`8A2E10`, HL Only `EDE7F6`/`4527A0`, Recall Check `FFFBE6`/`6B5B00`, Self-check `EAF4EA`/`2E6B2E`, Connections `F0F0FA`/`3A3A8C`, Answers `F2F2F2`/`404040`.

Column widths (sum 9360): 2-col def 2700+6660; equal 4680x2; 3-col 3120x3; 4-col 2340x4; narrow/wide 2000+7360; 3-col 2000+3680+3680.

---

## Library: `ib_notes.py` (write verbatim)
Helpers: `h1 h2 h3 body bullets spacer page_break def_table data_table big_picture prereqs exam_tip dont_confuse key_insight key_points diagram_box command_terms worked_example formula_box case_study evaluation hl_only recall_check self_check connections answer_key` and class `Doc(footer_text)` with `.add(*xml)`, `.image(path, width_in, caption)`, `.save(out)`. Text fields support `**bold**`; table cells support newlines and `- ` bullet lines; `bullets()` treats items starting with `>` as sub-bullets.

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


def runs(text, color='333333', sz=22, bold=False, italic=False):
    """Text -> runs. **double asterisks** = bold (use for mark-scheme keywords)."""
    out = ''
    for i, part in enumerate(re.split(r'\*\*', str(text))):
        if part == '':
            continue
        b = '<w:b/>' if (bold or i % 2 == 1) else ''
        it = '<w:i/>' if italic else ''
        out += (f'<w:r><w:rPr>{FONT}{b}{it}<w:color w:val="{color}"/><w:sz w:val="{sz}"/></w:rPr>'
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


def def_table(rows, widths=(2700, 6660)):
    """Term -> definition. Cells accept **bold**, newlines and '- ' bullet lines."""
    x = ''
    for i, (a, b) in enumerate(rows):
        fill = 'FFFFFF' if i % 2 == 0 else 'F5FAF7'
        x += f'<w:tr><w:trPr><w:cantSplit/></w:trPr>{_tc(a, widths[0], fill, True)}{_tc(b, widths[1], fill)}</w:tr>'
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


def big_picture(l):     return callout('THE BIG PICTURE (plain English)', l, 'E6F4FA', '0B5C7A')
def prereqs(l):         return callout('BEFORE YOU START: what you need to know', l, 'F5F5E6', '5C5C1A', bullet=True)
def exam_tip(l):        return callout('EXAM TIP', l, 'FFF8E1', '7A5500')
def dont_confuse(l):    return callout("DON'T CONFUSE", l, 'FDF0F0', '7A1A1A')
def key_insight(l):     return callout('KEY INSIGHT', l, 'E8F0F8', '1F5C99')
def key_points(l):      return callout('KEY POINTS', l, 'E8F5EE', GREEN, bullet=True)
def diagram_box(t, l):  return callout('DIAGRAM: ' + t, l, 'F3EEF9', '5B2D8E')
def command_terms(l):   return callout('COMMAND TERMS: what the examiner wants', l, 'EEF7F7', '0E6666', bullet=True)
def worked_example(l):  return callout('WORKED EXAMPLE', l, 'F2F2F2', '404040')
def formula_box(l):     return callout('FORMULAS', l, 'FFF3E6', '8A4B00')
def case_study(t, l):   return callout('CASE / EXAMPLE: ' + t, l, 'FBF0F7', '7A1F5C')
def evaluation(l):      return callout('EVALUATION POINTS (AO3)', l, 'FFF0EB', '8A2E10', bullet=True)
def hl_only(l):         return callout('HL ONLY', l, 'EDE7F6', '4527A0')
def recall_check(l):    return callout('RECALL CHECK (easy: did the basics land?)', l, 'FFFBE6', '6B5B00', bullet=True)
def self_check(l):      return callout('SELF-CHECK (exam-style: cover the page and answer)', l, 'EAF4EA', '2E6B2E', bullet=True)
def connections(l):     return callout('CONNECTIONS', l, 'F0F0FA', '3A3A8C', bullet=True)
def answer_key(l):      return callout('ANSWERS (mark yourself)', l, 'F2F2F2', '404040', bullet=True)


def _png_size(path):
    with open(path, 'rb') as f:
        d = f.read(24)
    return struct.unpack('>II', d[16:24])


class Doc:
    def __init__(self, footer_text='IB Learning Guide'):
        self.parts, self.images, self.footer_text = [], [], footer_text

    def add(self, *xml):
        self.parts.extend(xml)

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
d = Doc('IB Economics HL | 1.1-1.2')
d.add(h1('1.1 - What is Economics?'), body('Scope and how it is examined.'),
      prereqs(['Nothing needed: this is the starting point.']),
      h2('1.1.1 Scarcity'),
      big_picture(['People want more than there is enough resources to provide. Economics studies the choices that follow.']),
      def_table([('Scarcity', 'IB wording with **key terms** bold.')]),
      worked_example(['A student has 2 free hours: study or football. Choosing one gives up the other.']),
      spacer(), key_points(['Testable fact 1', 'Testable fact 2']),
      recall_check(['State what scarcity means.']), self_check(['Explain why scarcity leads to choice. (4 marks)']),
      answer_key(['Recall: ...', 'Self-check: ...']))
d.save('out/Guide.docx')
```

---

## Quality bar (check before sending)
- Every checklist item covered; HL-only items present and tagged; nothing invented.
- **A beginner can follow it:** no term used before it is explained; every sub-section opens with a plain-English big picture and has at least one concrete example.
- IB definitions and command-term-aligned depth throughout; evaluation points wherever discuss/evaluate can be asked.
- Every required diagram, formula and case is present and correct.
- All worked examples and answer-key answers independently re-checked.
- PDF visually checked (tables, callouts, diagrams, page breaks, symbols).
- Final message short: scope, flags, caveats.
