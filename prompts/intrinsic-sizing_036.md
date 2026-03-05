# Spec Paragraph Review: Intrinsic Sizing — paragraph 36/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: Issues Index (from `css-sizing-3.html`)
**Section ID**: `issues-index`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> 5.1. Intrinsic Sizes (2) #max-height Referenced in: 3.3. Box Edges for Sizing: the box-sizing property #valdef-width-auto Referenced in: 2. Terminology 2.1. Auto Box Sizes 3.1.2. Minimum Size Properties: the min-width and min-height properties 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values 3.2.1. “Behaving as auto” (2) (3) (4) 3.3. Box Edges for Sizing: the box-sizing property 5.1. Intrinsic Sizes (2) (3) (4) (5) 5.2. Intrinsic Contributions 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (2) (3) Recent Changes Additions since CSS Level 2 #automatic-size Referenced in: 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values (2) 3.2.1. “Behaving as auto” #automatic-minimum-size Referenced in: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (2) #valdef-max-width-none Referenced in: 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values #valdef-width-min-content Referenced in: 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values (2) (3) 3.3. Box Edges for Sizing: the box-sizing property 5.1. Intrinsic Sizes 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes Recent Changes Additions since CSS Level 2 #valdef-width-max-content Referenced in: 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values (2) (3) 5.1. Intrinsic Sizes Recent Changes Additions since CSS Level 2 #valdef-width-fit-content-length-percentage Referenced in:

**Full spec**: https://www.w3.org/TR/css-sizing-3/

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

