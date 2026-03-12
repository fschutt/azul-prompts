# Spec Paragraph Review: Width Calculation — group 21/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:7f4f68`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: width, margin-right, auto

> This value is the same as none , except that the exclusion area of the impacted lines is increased as necessary for its end-edge to land on the character grid, i.e. to be a multiple of ( 1ic + letter-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-letter-spacing) ) as computed on the containing block. The justify-self (https://www.w3.org/TR/css-align-3/#propdef-justify-self) property can then be used to align the initial letter box within the exclusion area. Diagram of Japanese initial letter in vertical writing mode Note: In this example, the exclusion area for the drop initial is larger than its glyph in order to preserve inline-axis alignment. Note: This value is also at-risk. <length (https://www.w3.org/TR/css-values-4/#length-value) <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) This value behaves the same as first (https://www.w3.org/TR/css-values-4/#percentage-value) except that the adjustment to the first line is given explicitly instead of being inferred from the glyph shape. (https://www.w3.org/TR/css-values-4/#length-value) This really needs font-relative lengths to be relative to the used size. Note: This value exists because it is easier to implement. Authors are encouraged to use the first value and to set margins to control spacing, and to use this as a fallback for glyph detection if necessary. In the following example, UAs that support first will use the glyph outline plus the specified margin in order to place the first line, whereas UAs that only support <length (https://www.w3.org/TR/css-values-4/#length-value) or <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) values will pull in the first line by 40% of the initial letter’s width (and then add the margin to that point). h1 + p:first-letter { initial-letter: 3; /* 3-line drop-cap */ initial-letter-wrap: first; margin-right: 0.1em; } @supports (not (initial-letter-wrap: first)) { /* Classes auto-generated on paragraphs to match first letter. */ p.A:first-letter { initial-letter-wrap: -40%; /* Start of glyph outline, assuming correct font. */ } } (https://www.w3.org/TR/css-values-4/#percentage-value) These values and related annoyance is likely unnecessary if someone submits a patch to Blink to support first (https://www.w3.org/TR/css-values-4/#length-value) . Edit figure to show how auto behaves in varying contexts p::first-letter { initial-letter: 3; initial-letter-wrap: none; } Ordinary initial letter with no wrapping.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

