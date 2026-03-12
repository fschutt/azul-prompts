# Spec Paragraph Review: Positioning — group 100/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:c31c24`)

**Source**: Changes Since 2020 Candidate Recommendation (from `css-display-3.html`)
**Section ID**: `changes-2020`
**Matched keywords**: position, absolute

> Behaves as Computes to inline … . Note: Although these keywords and their equivalents compute to the same value, their specified values (https://www.w3.org/TR/css-cascade-5/#specified-value) remain distinct. Note: The getComputedStyle() (https://www.w3.org/TR/cssom-1/#dom-window-getcomputedstyle) serialization rules will always output these precomposed keywords rather than the equivalent two-keyword pairs due to the shortest, most backwards-compatible serialization principle (https://www.w3.org/TR/cssom-1/#serializing-css-values) . Clarified that blockification and inlinification are computed value (https://www.w3.org/TR/css-cascade-5/#computed-value) changes. ( Issue 6251 ) Some layout effects require blockification or inlinification of the box type, which sets the box’s computed (https://www.w3.org/TR/css-cascade-5/#computed-value) outer display type to block or inline (respectively). Added definition for block layout to glossary, for convenience. Updated references to CSS Grid Layout (https://www.w3.org/TR/css-grid/) . Various minor editorial clarifications and cross-linking improvements. Changes Since 2019 Candidate Recommendation Changes since the 11 July 2019 Candidate Recommendation (https://www.w3.org/TR/2019/CR-css-display-3-20190711/) include: Merged in additional prose from [CSS2] into the definition of containing block . Clarified that, for the purpose of CSS, DOM nodes other than elements and text are ignored. (Some source documents start from more complex trees, such as the DOM, which can have comment nodes and other types of things. For the purposes of CSS, all of these additional types of nodes are ignored, as if they didn’t exist.) Improved/moved glossary definitions relating to absolute positioning (https://www.w3.org/TR/css-position-3/#absolute-position) . Changes since the 28 August 2018 Candidate Recommendation (https://www.w3.org/TR/2018/CR-css-display-3-20180828/) include: Defined box tree parentage; see parent box . Added definition of absolutely positioned (https://www.w3.org/TR/css-position-3/#absolute-position) to the glossary; copied from CSS2 (https://www.w3.org/TR/CSS2/visuren.html#absolutely-positioned) for easier referencing.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

