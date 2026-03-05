# Spec Paragraph Review: Intrinsic Sizing — paragraph 28/50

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

> 2.1. Auto Box Sizes 5.1. Intrinsic Sizes #fallback Referenced in: 2. Terminology #stretch-fit-size Referenced in: 2.1. Auto Box Sizes (2) 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values #max-content Referenced in: 2.1. Auto Box Sizes (2) (3) (4) 2.2. Intrinsic Size Contributions 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values 3.4. New Column Sizing Values: the min-content, max-content, and fit-content() values 5.1. Intrinsic Sizes (2) (3) (4) (5) (6) Recent Changes #max-content-inline-size Referenced in: 3.4. New Column Sizing Values: the min-content, max-content, and fit-content() values #max-content-block-size Referenced in: 2.1. Auto Box Sizes #min-content Referenced in: 2.1. Auto Box Sizes (2) (3) (4) (5) (6) 2.2. Intrinsic Size Contributions 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values 3.4. New Column Sizing Values: the min-content, max-content, and fit-content() values 5.1. Intrinsic Sizes (2) (3) (4) (5) #min-content-inline-size Referenced in: 3.4. New Column Sizing Values: the min-content, max-content, and fit-content() values #fit-content-size Referenced in: 3.2. Sizing Values: the <length-percentage , auto | none, min-content, max-content, and fit-content() values Recent Changes #intrinsic-size Referenced in: 2.1. Auto Box Sizes 5.1. Intrinsic Sizes (2) (3) (4) Recent Changes #max-content-contribution Referenced in: 2.2. Intrinsic Size Contributions 2.3.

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

