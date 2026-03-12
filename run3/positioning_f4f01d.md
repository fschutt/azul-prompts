# Spec Paragraph Review: Positioning — group 131/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:f4f01d`)

**Source**: 2.2. Intrinsic Size Contributions (from `css-sizing-3.html`)
**Section ID**: `contributions`
**Matched keywords**: relative

> The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s min-content size . intrinsic size contribution A max-content contribution , min-content contribution , or similarly-calculated content-based size contribution. Intrinsic size contributions are based on the outer size of the box; for this purpose auto margins are treated as zero. 2.3. Intrinsic Size Constraints max-content constraint A sizing constraint imposed by the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) that causes it to produce its max-content contribution . min-content constraint A sizing constraint imposed by the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) that causes it to produce its min-content contribution . preferred aspect ratio A width:height ratio inherent to a box, which biases various sizing algorithms to produce a size consistent with that aspect ratio insofar as possible while honoring other sizing inputs. Unless otherwise specified, a box’s preferred aspect ratio is its natural aspect ratio (https://www.w3.org/TR/css-images-3/#natural-aspect-ratio) if it has one and is applied to its content box (https://www.w3.org/TR/css-box-4/#content-box) . Most boxes do not have a preferred aspect ratio . 3. Specifying Box Sizes 3.1. Sizing Properties This section defines the sizing properties width , height , min-width , min-height , max-width , and max-height . Their potential values are defined in the next section, § 3.2 Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values . Note: Additional flow-relative (https://www.w3.org/TR/css-writing-modes-4/#flow-relative) aliases to these properties are defined in [CSS-LOGICAL-1] . We would like to define shorthands for each pair of sizing properties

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

