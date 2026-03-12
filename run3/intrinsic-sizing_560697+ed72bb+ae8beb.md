# Spec Paragraph Review: Intrinsic Sizing — group 5/19

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:560697`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, intrinsic size

> If the available space in a given axis is definite , equal to clamp( min-content size , stretch-fit size , max-content size ) (i.e. max( min-content size , min( max-content size , stretch-fit size )) ). When sizing under a min-content constraint , equal to the min-content size . Otherwise, equal to the max-content size in that axis. Note: This is called the “shrink-to-fit” width in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and CSS Multi-column Layout § 3.4 (https://www.w3.org/TR/css3-multicol/#pseudo-algorithm) . intrinsic size A max-content size or min-content size , i.e. a size arising primarily from the size of the content. (Some uses of this term may refer also to sizes derived primarily from one of these two sizes.) Replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) frequently derive their intrinsic size from their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) . 2.2. Intrinsic Size Contributions max-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s max-content size . min-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s min-content size . intrinsic size contribution A max-content contribution , min-content contribution , or similarly-calculated content-based size contribution. Intrinsic size contributions are based on the outer size of the box; for this purpose auto margins are treated as zero. 2.3. Intrinsic Size Constraints max-content constraint A sizing constraint imposed by the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) that causes it to produce its max-content contribution .

## Spec Paragraph 2 (tag: `intrinsic-sizing:ed72bb`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, intrinsic size

> A max-content size or min-content size , i.e. a size arising primarily from the size of the content. (Some uses of this term may refer also to sizes derived primarily from one of these two sizes.) Replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) frequently derive their intrinsic size from their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) . 2.2. Intrinsic Size Contributions max-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s max-content size . min-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s min-content size . intrinsic size contribution A max-content contribution , min-content contribution , or similarly-calculated content-based size contribution. Intrinsic size contributions are based on the outer size of the box; for this purpose auto margins are treated as zero. 2.3. Intrinsic Size Constraints max-content constraint A sizing constraint imposed by the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) that causes it to produce its max-content contribution . min-content constraint A sizing constraint imposed by the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) that causes it to produce its min-content contribution . preferred aspect ratio A width:height ratio inherent to a box, which biases various sizing algorithms to produce a size consistent with that aspect ratio insofar as possible while honoring other sizing inputs. Unless otherwise specified, a box’s preferred aspect ratio is its natural aspect ratio (https://www.w3.org/TR/css-images-3/#natural-aspect-ratio) if it has one and is applied to its content box (https://www.w3.org/TR/css-box-4/#content-box) . Most boxes do not have a preferred aspect ratio . 3. Specifying Box Sizes

## Spec Paragraph 3 (tag: `intrinsic-sizing:ae8beb`)

**Source**: 4.1. Percentage Sizing (from `css-sizing-3.html`)
**Section ID**: `percentage-sizing`
**Matched keywords**: min-content, max-content, intrinsic size

> < article style = "height: 60em" < figure style = "height: 50%;" < img style = "height: 50%;" </ figure </ article the <figure would be 30em tall = 50% of the definite 60em height of the <article the <img would be 15em tall = 50% of the <figure ’s height (which is itself definite because it’s a percentage resolved against a definite length) See § 5.2.1 Intrinsic Contributions of Percentage-Sized Boxes for details on how to resolve percentages when the size of the containing block (https://www.w3.org/TR/css-display-3/#containing-block) depends on the size of its content. 5. Intrinsic Size Determination Intrinsic sizing determines sizes based on the contents of an element, without regard for its context. 5.1. Intrinsic Sizes The min-content size of a box in each axis is the size it would have if it was a float given an auto size in that axis (and no minimum or maximum size in that axis) and if its containing block was zero -sized in that axis. (In other words, the minimum size it has when sized as “shrink-to-fit”.) The max-content size of a box in each axis is the size it would have if it was a float given an auto size in that axis (and no minimum or maximum size in that axis), and if its containing block was infinitely -sized in that axis. (In other words, the maximum size it has when sized as “shrink-to-fit”.) The min-content size and max-content size are collectively referred to as the intrinsic sizes . Note: When the box has a preferred aspect ratio , size constraints in the opposite dimension will transfer through and can affect the auto size in the considered one. See CSS2§10 (https://www.w3.org/TR/CSS2/visudet.html) . This specification does not define how to determine the sizes of floats. Please refer to [CSS2] . However, the intrinsic sizes of replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) without natural sizes (https://www.w3.org/TR/css-images-3/#natural-size) are defined below: If it has a preferred aspect ratio : For the min-content size , use zero.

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

