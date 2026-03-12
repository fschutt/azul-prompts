# Spec Paragraph Review: Block Formatting Context — group 51/69

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:30def2`)

**Source**: 3.2. Block Flow Direction: the writing-mode property (from `css-writing-modes-4.html`)
**Section ID**: `block-flow`
**Matched keywords**: vertical

> The content of replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) do not rotate due to the writing mode: images and external content such as from <iframe s, for example, remain upright, and the default object size of 300px×150px does not re-orient. However embedded replaced content involving text (such as MathML content or form elements) should match the replaced element’s writing mode and line orientation if the UA supports such a vertical writing mode for the replaced content.

## Spec Paragraph 2 (tag: `block-formatting-context:f2cd5e`)

**Source**: 5.1.3. Obsolete: the SVG1.1 glyph-orientation-vertical property (from `css-writing-modes-4.html`)
**Section ID**: `glyph-orientation`
**Matched keywords**: vertical

> Some SVG user agents will need to process documents containing the obsolete SVG glyph-orientation-vertical property, which was defined to accept an auto keyword as well as <angle (https://www.w3.org/TR/css3-values/#angle-value) and <integer (https://www.w3.org/TR/css3-values/#integer-value) values representing multiples of 90°. While supporting this property is optional , UAs that do so must alias glyph-orientation-vertical as a shorthand of text-orientation (https://www.w3.org/TR/css3-values/#integer-value) as follows:

## Spec Paragraph 3 (tag: `block-formatting-context:3093e2`)

**Source**: 3.1. Introduction to Vertical Writing (from `css-writing-modes-4.html`)
**Section ID**: `vertical-intro`
**Matched keywords**: vertical

> Unlike languages that use the Latin script which are primarily laid out horizontally, Asian languages such as Chinese and Japanese can be laid out vertically. The Japanese example below shows the same text laid out horizontally and vertically. In the horizontal case, text is read from left to right, top to bottom. For the vertical case, the text is read top to bottom, right to left. Indentation from the left edge in the left-to-right horizontal case translates to indentation from the top edge in the top-to-bottom vertical case.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

