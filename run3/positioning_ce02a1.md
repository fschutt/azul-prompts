# Spec Paragraph Review: Positioning — group 29/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:ce02a1`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: position, relative, absolute, out-of-flow

> A box is out-of-flow if it is extracted from its expected position and interaction with surrounding content and laid out using a different paradigm outside the normal flow of content in its parent formatting context. This occurs if the box is floated (via float ) or absolutely positioned (https://www.w3.org/TR/css-position-3/#absolute-position) (via position (https://www.w3.org/TR/css-position-3/#propdef-position) ). A box is in-flow if it is not out-of-flow . Note: Some formatting contexts inhibit floating, so that an element with float: left is not necessarily out-of-flow . document order The order in which boxes or content occurs in the document (which can be different from the order in which it appears for rendering). For the purpose of determining the relative order of pseudo-elements, the box-tree order is used, see CSS Pseudo-Elements 4 § 4 Tree-Abiding Pseudo-elements (https://www.w3.org/TR/css-pseudo-4/#treelike) . See [CSS2] Chapter 9 (https://www.w3.org/TR/CSS2/visuren.html) for a fuller definition of these terms. Appendix B: Effects of display: contents on Unusual Elements This section is (currently) non-normative. Some elements aren’t rendered purely by CSS box concepts; for example, replaced elements (such as img ), many form controls (such as input ), and SVG elements. This appendix defines how they interact with display: contents . HTML Elements br wbr meter progress canvas embed object audio iframe img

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

