# Spec Paragraph Review: Width Calculation — group 38/47

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:7b2128`)

**Source**: 3.2. Sizing Values: the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , auto (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: width, auto

> Use the fit-content formula with the available space replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) )) , where the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) values are invalid. In all cases, the used value is floored to preserve a non-negative inner size (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) . Note: The min-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , max-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , and fit-content() values are new in Level 3. Note: The flex-basis (https://www.w3.org/TR/css-flexbox-1/#propdef-flex-basis) property hereby also gains these new keywords, as its values are defined by reference to < width . Note: This section previously defined stretch (https://www.w3.org/TR/css-sizing-4/#valdef-width-stretch) and fit-content (https://www.w3.org/TR/css-sizing-4/#valdef-width-fit-content) as keywords representing the stretch-fit size and fit-content size , respectively. These keywords have been deferred to Level 4 (along with an additional contain (https://www.w3.org/TR/css-sizing-4/#valdef-width-contain) keyword that behaves similarly to stretch but preserves the preferred aspect ratio , if any) to better work out the implications in situations with indefinite available space . 3.2.1. “Behaving as auto ” To have a common term for both when width / height computes to auto and when it is defined to behave as if auto were specified (as in the case of block percentage heights (https://www.w3.org/TR/CSS2/visudet.html#the-height-property) resolving against an indefinite size, see CSS2§10.5 (https://www.w3.org/TR/CSS2/visudet.html#the-height-property) ), the property is said to behave as auto in both of these cases.

## Spec Paragraph 2 (tag: `width-calculation:bf694a`)

**Source**: 3.2. Sizing Values: the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , auto (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: width, auto

> No limit on the size of the box. min-content Use the min-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . max-content Use the max-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . fit-content( <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) ) Use the fit-content formula with the available space (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) )) , where the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) values are invalid. In all cases, the used value is floored to preserve a non-negative inner size (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) . Note: The min-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , max-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , and fit-content() values are new in Level 3. Note: The flex-basis (https://www.w3.org/TR/css-flexbox-1/#propdef-flex-basis) property hereby also gains these new keywords, as its values are defined by reference to < width . Note: This section previously defined stretch (https://www.w3.org/TR/css-sizing-4/#valdef-width-stretch) and fit-content (https://www.w3.org/TR/css-sizing-4/#valdef-width-fit-content) as keywords representing the stretch-fit size and fit-content size , respectively. These keywords have been deferred to Level 4 (along with an additional contain (https://www.w3.org/TR/css-sizing-4/#valdef-width-contain) keyword that behaves similarly to stretch but preserves the preferred aspect ratio , if any)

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

