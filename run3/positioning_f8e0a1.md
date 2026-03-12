# Spec Paragraph Review: Positioning — group 59/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:f8e0a1`)

**Source**: 3.1. (from `css-position-3.html`)
**Section ID**: `insets`
**Matched keywords**: position, fixed, positioned element

> Represents an unconstrained inset; the exact meaning depends on the positioning scheme . Note: For fixed positioned elements, using large values or negative values can easily move elements outside the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) and make the contents unreachable through scrolling or other means. 3.2. Box Insets Shorthands: the inset-block , inset-inline , and inset properties Name: inset-block , inset-inline Value: (https://www.w3.org/TR/css-values/#value-defs) <'top' {1,2} (https://www.w3.org/TR/css-values-4/#mult-num-range) Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) positioned elements Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) see individual properties Computed value: (https://www.w3.org/TR/css-cascade/#computed) see individual properties Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) by computed value type The inset-block and inset-inline properties are shorthand properties (https://www.w3.org/TR/css-cascade-5/#shorthand-property) for setting inset-block-start + inset-block-end or inset-inline-start + inset-inline-end , respectively, in a single declaration. The first component value sets the start (https://www.w3.org/TR/css-writing-modes-4/#start) side, the second sets the end (https://www.w3.org/TR/css-writing-modes-4/#end) ; if omitted, the second value defaults to the first. Name: inset Value: (https://www.w3.org/TR/css-values/#value-defs) <'top' {1,4} (https://www.w3.org/TR/css-values-4/#mult-num-range) Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to)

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

