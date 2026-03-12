# Spec Paragraph Review: Inline-Block — group 11/11

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Inline-Block** (id: `inline-block`): Inline-block box generation and layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/layout_tree.rs` (2352 lines)

## Spec Paragraph 1 (tag: `inline-block:939f05`)

**Source**: 4.2.1. Alignment Baseline Source: the baseline-source longhand (from `css-inline-3.html`)
**Section ID**: `baseline-source`
**Matched keywords**: inline-block

> Specifies last-baseline alignment (https://www.w3.org/TR/css-align-3/#last-baseline-alignment) for inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) , first-baseline alignment (https://www.w3.org/TR/css-align-3/#first-baseline-alignment) for everything else. first Specifies first-baseline alignment (https://www.w3.org/TR/css-align-3/#first-baseline-alignment) . last Specifies last-baseline alignment (https://www.w3.org/TR/css-align-3/#last-baseline-alignment) . See CSS Box Alignment 3 § 9.1 Determining the Baselines of a Box (https://www.w3.org/TR/css-align-3/#baseline-export) for how to find the baselines of boxes other than inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) . 4.2.2. Alignment Baseline Type: the alignment-baseline longhand Name: alignment-baseline Value: (https://www.w3.org/TR/css-values/#value-defs) baseline | (https://www.w3.org/TR/css-values-4/#comb-one) text-bottom | alphabetic | ideographic | middle | central | mathematical | text-top Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) inline-level boxes, flex items, grid items, table cells, and SVG text content elements (https://www.w3.org/TR/SVG2/text.html#TermTextContentElement) Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the box’s alignment baseline : the baseline used to align the box prior to applying its post-alignment shift (if applicable). Values are defined as follows: baseline Use the dominant baseline choice of the parent. text-bottom Use the text-under baseline . alphabetic

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-boxes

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

