# Spec Paragraph Review: Positioning — group 30/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:495cec`)

**Source**: 3.5.2. (from `css-position-3.html`)
**Section ID**: `staticpos-rect`
**Matched keywords**: position, fixed, static position, positioned element

> Finding the static position and the static-position rectangle assumes that both float (https://www.w3.org/TR/CSS2/visuren.html#propdef-float) and clear (https://www.w3.org/TR/CSS2/visuren.html#propdef-clear) (as well as position ) have their initial values (https://www.w3.org/TR/css-cascade-5/#initial-value) , and can consequently require assuming a different hypothetical value for display (https://www.w3.org/TR/css-display-4/#propdef-display) as well. (The containing block (https://www.w3.org/TR/css-display-4/#containing-block) the element would have had under these conditions is the static-position containing block .) To the extent the box alignment properties (https://www.w3.org/TR/css-align-3/#box-alignment-properties) have an effect, they use the static-position containing block as the effective containing block , including using its writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) for resolving alignment axes and directions. Additionally, the containing block of fixed positioned elements is assumed to be the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) instead of the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) , and all scroll containers (https://www.w3.org/TR/css-overflow-3/#scroll-container) should be assumed to be scrolled to their initial scroll position (https://www.w3.org/TR/css-overflow-3/#initial-scroll-position) . Lastly, all auto margins on the box itself are treated as zero.

## Spec Paragraph 2 (tag: `positioning:418c74`)

**Source**: 3.1. (from `css-position-3.html`)
**Section ID**: `insets`
**Matched keywords**: position, relative, fixed, positioned element

> The inset is a percentage relative to the containing block (https://www.w3.org/TR/css-display-4/#containing-block) ’s size in the corresponding axis (e.g. width for left or right , height for top and bottom ). For sticky positioned boxes, the inset is instead relative to the relevant scrollport (https://www.w3.org/TR/css-overflow-3/#scrollport) ’s size. Negative values are allowed. auto Represents an unconstrained inset; the exact meaning depends on the positioning scheme . Note: For fixed positioned elements, using large values or negative values can easily move elements outside the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) and make the contents unreachable through scrolling or other means. 3.2. Box Insets Shorthands: the inset-block , inset-inline , and inset properties Name: inset-block , inset-inline Value: (https://www.w3.org/TR/css-values/#value-defs) <'top' {1,2} (https://www.w3.org/TR/css-values-4/#mult-num-range) Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) positioned elements Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) see individual properties Computed value: (https://www.w3.org/TR/css-cascade/#computed) see individual properties Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) by computed value type The inset-block and inset-inline properties are shorthand properties (https://www.w3.org/TR/css-cascade-5/#shorthand-property) for setting inset-block-start + inset-block-end or inset-inline-start + inset-inline-end ,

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

