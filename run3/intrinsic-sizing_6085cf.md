# Spec Paragraph Review: Intrinsic Sizing — group 7/19

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:6085cf`)

**Source**: 8.1. First Line Indentation: the text-indent property (from `css-text-3.html`)
**Section ID**: `text-indent-property`
**Matched keywords**: min-content, max-content, intrinsic size

> Indentation affects the first line of each block container and each line after a forced line break (but not lines after a soft wrap break ). hanging Inverts which lines are affected. If text-align is start and text-indent is 5em in left-to-right text with no floats present, then first line of text will start 5em into the block: Since CSS1 it has been possible to indent the first line of a block element 5em by setting the 'text-indent' property to '5em'. If we add the hanging keyword, then the first line will start flush, but other lines will be indented 5em: In CSS3 we can instead indent all other lines of the block element by 5em by setting the 'text-indent' property to 'hanging 5em'. Since the text-indent property only affects the “first formatted line”, a line after a forced break will not be indented. For example, in the middle of this paragraph is an equation, which is centered: x + y = z The first line after the equation is flush (else it would look like we started a new paragraph). However, sometimes (as in poetry or code), it is appropriate to indent each line that happens to be long enough to wrap. In the following example, text-indent is given a value of 3em hanging each-line , giving the third line of the poem a hanging indent where it soft-wraps at the block’s right boundary: In a short line of text There need be no wrapping, But when we go on and on and on and on, Sometimes a soft break Can help us stay on the page. Note: Since the text-indent property inherits, when specified on a block element, it will affect descendant inline-block elements. For this reason, it is often wise to specify text-indent: 0 on elements that are specified display: inline-block (https://www.w3.org/TR/css-display-3/#propdef-display) . 8.2. Hanging Glyphs When a glyph at the start or end edge of a line hangs , it is not considered when measuring the line’s contents for fit, alignment, or justification. Depending on the line’s alignment/justification, this can result in the mark being placed outside the line box. The hanging glyph is also not taken into account when computing intrinsic sizes (https://www.w3.org/TR/css-sizing-3/#intrinsic-size) ( min-content size (https://www.w3.org/TR/css-sizing-3/#min-content) and max-content size (https://www.w3.org/TR/css-sizing-3/#max-content) ), and any sizes derived thereof. (The interaction of this measurement and kerning is currently UA-defined; the CSSWG welcomes advice on this point.) A hanging glyph is still enclosed inside its parent inline box

**Full spec**: https://www.w3.org/TR/css-sizing-3/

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

