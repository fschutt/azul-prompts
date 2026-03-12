# Spec Paragraph Review: Positioning — group 11/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:94ef0f`)

**Source**: Informative References (from `css-position-3.html`)
**Section ID**: `informative`
**Matched keywords**: position, relative, absolute, fixed, positioned element

> Tab Atkins Jr.. CSS Will Change Module Level 1 (https://www.w3.org/TR/css-will-change-1/) . 5 May 2022. CRD. URL: https://www.w3.org/TR/css-will-change-1/ (https://www.w3.org/TR/css-will-change-1/) Property Index Name Value Initial Applies to Inh. %ages Anim­ation type Canonical order Com­puted value Logical property group bottom auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset inset <'top' {1,4} auto positioned elements no see individual properties by computed value type per grammar see individual properties inset-block <'top' {1,2} auto positioned elements no see individual properties by computed value type per grammar see individual properties inset-block-end auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset inset-block-start auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset inset-inline <'top' {1,2} auto positioned elements no see individual properties by computed value type per grammar see individual properties inset-inline-end auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset inset-inline-start auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset left auto | <length-percentage auto positioned elements no refer to size of containing block; see prose by computed value type per grammar the keyword auto or a computed <length-percentage value inset position static | relative | absolute | sticky | fixed static all elements except table-column-group and table-column no N/A discrete per grammar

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

