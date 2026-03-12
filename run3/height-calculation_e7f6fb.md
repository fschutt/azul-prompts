# Spec Paragraph Review: Height Calculation — group 14/30

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:e7f6fb`)

**Source**: A.3: Synthesizing Baselines for Atomic Inlines (from `css-inline-3.html`)
**Section ID**: `baseline-synthesis-box`
**Matched keywords**: height, margin-bottom

> img[src^="/text/"] { height: 1em; /* Size to match adjacent text */ margin-bottom: -0.2em; /* Baseline at 20% above bottom */ } ... <p This is some text with words written in an unencoded script: <img src="/text/ch3439.png" alt="..." <img src="/text/ch3440.png" alt="..." <img src="/text/ch3442.png" alt="..." Note: A future level of CSS may include a way of specifying a full baseline table for replaced elements. (This will probably look like a baseline-table property that accepts [<baseline-keyword <percentage ]+ .) Changes Changes since the 12 August 2024 Working Draft (https://www.w3.org/TR/2024/WD-css-inline-3-20240812/) : Made both values of <text-edge required. ( Issue 10703 ) Made text-box-edge inherit; text-box-trim references the relevant value applied to the affected line box(es). ( Issue 10904 ) Defined behavior of text-box-trim at fragmentation (https://www.w3.org/TR/css-break-4/#fragmentation) breaks. ( Issue 5335 ) Defined behavior of text-box-trim on multi-column containers (https://www.w3.org/TR/css-multicol-1/#multi-column-container) , and clarified its application to (and through) other formatting contexts. ( Issue 5335 , Issue 11038 ) Renamed “invisible line boxes” to phantom line boxes for consistency with CSS2 (https://www.w3.org/TR/CSS2/visuren.html#phantom-line-box) and to help clarify that they are “invisible” to layout, not just painting. Changes since the 8 August 2024 Working Draft (https://www.w3.org/TR/2024/WD-css-inline-3-20240808/) : Some minor clean-up of references to text-box-edge left over from when it also represented line-fit-edge . Adjusted text-box-edge: auto to reference line-fit-edge on the affected line box rather than computing to the line-fit-edge of the specifying element. Changes since the 1 April 2023 Working Draft (https://www.w3.org/TR/2023/WD-css-inline-3-20230401/) : Split text-box-edge into two properties—​ text-box-edge for controlling the text-box-trim edge and line-fit-edge for controlling line box sizing—​and added the text-box shorthand (https://www.w3.org/TR/css-cascade-5/#shorthand-property) .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

## Instructions

1. Read the source files above
2. For EACH spec paragraph, find the code that implements (or should implement) what it describes
3. Check:
   - Is the requirement from each paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraphs handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

For EACH paragraph, respond with:

**PARAGRAPH N** (tag: `<tag>`):

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

