# Spec Paragraph Review: Replaced Elements — group 9/9

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Replaced Elements** (id: `replaced-elements`): Intrinsic ratio sizing for images, video, canvas

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `replaced-elements:4f494d`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: replaced element

> The content of replaced elements is not considered in the CSS formatting model; however, their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) are used in various layout calculations. Replaced elements always establish an independent formatting context .

## Spec Paragraph 2 (tag: `replaced-elements:2538a7`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: replaced element

> User agents may consider a replaced element to not have any natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) if it is believed that those dimensions could leak sensitive information to a third party. For example, if an HTML document changed natural size depending on the user’s bank balance, then the UA might want to act as if that resource had no natural dimensions .

## Spec Paragraph 3 (tag: `replaced-elements:af1e68`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: replaced element

> A block container that establishes a new block formatting context . BFC Abbreviation for block formatting context or block formatting context root . Has various informal definitions referring to boxes which contain internal floats, exclude external floats, and suppress margin collapsing, and may therefore refer specifically to one of: a block container that establishes a new block formatting context for its contents a block box (i.e. a block-level block container) that establishes a block formatting context for its contents (as distinguished from a block box which does not) (very loosely) any block-level box that establishes a new formatting context (other than an inline formatting context) out-of-flow in-flow A box is out-of-flow if it is extracted from its expected position and interaction with surrounding content and laid out using a different paradigm outside the normal flow of content in its parent formatting context. This occurs if the box is floated (via float ) or absolutely positioned (https://www.w3.org/TR/css-position-3/#absolute-position) (via position (https://www.w3.org/TR/css-position-3/#propdef-position) ). A box is in-flow if it is not out-of-flow . Note: Some formatting contexts inhibit floating, so that an element with float: left is not necessarily out-of-flow . document order The order in which boxes or content occurs in the document (which can be different from the order in which it appears for rendering). For the purpose of determining the relative order of pseudo-elements, the box-tree order is used, see CSS Pseudo-Elements 4 § 4 Tree-Abiding Pseudo-elements (https://www.w3.org/TR/css-pseudo-4/#treelike) . See [CSS2] Chapter 9 (https://www.w3.org/TR/CSS2/visuren.html) for a fuller definition of these terms. Appendix B: Effects of display: contents on Unusual Elements This section is (currently) non-normative. Some elements aren’t rendered purely by CSS box concepts; for example, replaced elements (such as img ), many form controls (such as input ),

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

