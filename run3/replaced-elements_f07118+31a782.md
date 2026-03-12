# Spec Paragraph Review: Replaced Elements — group 7/9

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Replaced Elements** (id: `replaced-elements`): Intrinsic ratio sizing for images, video, canvas

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `replaced-elements:f07118`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: replaced element

> A non-replaced element is one that is not replaced , i.e. whose rendering is dictated by the CSS model.

## Spec Paragraph 2 (tag: `replaced-elements:31a782`)

**Source**: Appendix B: Effects of display: contents on Unusual Elements (from `css-display-3.html`)
**Section ID**: `unbox`
**Matched keywords**: replaced element

> Some elements aren’t rendered purely by CSS box concepts; for example, replaced elements (such as img ), many form controls (such as input ), and SVG elements.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-width, https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-height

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

