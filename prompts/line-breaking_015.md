# Spec Paragraph Review: Line Breaking — paragraph 15/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (521 lines)

## Spec Paragraph to Verify

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, soft wrap, word-break, overflow-wrap

> 窓ぎわの トットちゃん Result in your browser 窓ぎわの トットちゃん 窓ぎわの トットちゃん When shaping scripts such as Arabic are allowed to break within words due to break-all the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For compatibility with legacy content, the word-break property also supports a deprecated break-word keyword. When specified, this has the same effect as word-break: normal and overflow-wrap: anywhere , regardless of the actual value of the overflow-wrap property. 5.3. Line Breaking Strictness: the line-break property Name: line-break Value: auto | loose | normal | strict | anywhere Initial: auto Applies to: text Inherited: yes Percentages: n/a Computed value: specified keyword Canonical order: n/a Animation type: discrete This property specifies the strictness of line-breaking rules applied within an element: especially how wrapping interacts with punctuation and symbols. Values have the following meanings: auto The UA determines the set of line-breaking restrictions to use, and it may vary the restrictions based on the length of the line; e.g., use a less restrictive set of line-break rules for short lines. loose Breaks text using the least restrictive set of line-breaking rules. Typically used for short lines, such as in newspapers. normal Breaks text using the most common set of line-breaking rules. strict Breaks text using the most stringent set of line-breaking rules. anywhere There is a soft wrap opportunity around every typographic character unit ,

**Full spec**: https://www.w3.org/TR/css-text-3/#line-breaking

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

