# Spec Paragraph Review: Width Calculation — paragraph 43/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 3.4. New Column Sizing Values: the min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `column-sizing`
**Matched keywords**: width, auto, shrink-to-fit

> Specifies the optimal column width as the max-content inline size of the multi-column container’s contents. fit-content( <length-percentage ) Specifies the optimal column width as min( max-content size , max( min-content size , <length-percentage )) Note: The column width never varies by column. When the column width is informed by the multi-column container’s contents (as in the keywords above), all of its contents are taken under consideration and the calculated width is shared by all the columns. 4. Extrinsic Size Determination Extrinsic sizing determines sizes based on the context of an element, without regard for its contents. 4.1. Percentage Sizing Percentages specify sizing of a box with respect to the box’s containing block . For example, in the following markup: < article style = "height: 60em" < figure style = "height: 50%;" < img style = "height: 50%;" </ figure </ article the <figure would be 30em tall = 50% of the definite 60em height of the <article the <img would be 15em tall = 50% of the <figure ’s height (which is itself definite because it’s a percentage resolved against a definite length) See § 5.2.1 Intrinsic Contributions of Percentage-Sized Boxes for details on how to resolve percentages when the size of the containing block depends on the size of its content. 5. Intrinsic Size Determination Intrinsic sizing determines sizes based on the contents of an element, without regard for its context. 5.1. Intrinsic Sizes The min-content size of a box in each axis is the size it would have if it was a float given an auto size in that axis (and no minimum or maximum size in that axis) and if its containing block was zero -sized in that axis. (In other words, the minimum size it has when sized as “shrink-to-fit”.)

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

## Instructions

1. Read the source files above
2. Find the code that implements (or should implement) what this paragraph describes
3. Check:
   - Is the requirement from this paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraph handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

