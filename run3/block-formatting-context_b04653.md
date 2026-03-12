# Spec Paragraph Review: Block Formatting Context — group 65/69

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:b04653`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: block formatting context

> A formatting context is the environment into which a set of related boxes are laid out. Different formatting contexts lay out their boxes according to different rules. For example, a flex formatting context (https://www.w3.org/TR/css-flexbox-1/#flex-formatting-context) lays out boxes according to the flex layout (https://www.w3.org/TR/css-flexbox-1/#flex-layout) rules [CSS-FLEXBOX-1] , whereas a block formatting context lays out boxes according to the block-and-inline layout rules [CSS2] . Additionally, some types of formatting contexts interleave and co-exist: for example, an inline formatting context exists within and interacts with the block formatting context of the element that establishes it, and a ruby container (https://www.w3.org/TR/css-ruby-1/#ruby-container) overlays a ruby formatting context (https://www.w3.org/TR/css-ruby-1/#ruby-formatting-context) over the inline formatting context in which its ruby base container (https://www.w3.org/TR/css-ruby-1/#ruby-base-container-box) participates. A box either establishes a new independent formatting context or continues the formatting context of its containing block. In some cases, it might additionally establish a new (non-independent) co-existing formatting context. Unless otherwise specified, however, establishing a new formatting context creates an independent formatting context . The type of formatting context established by the box is determined by its inner display type . E.g. a grid container (https://www.w3.org/TR/css-grid-2/#grid-container) establishes a new grid formatting context (https://www.w3.org/TR/css-grid-2/#grid-formatting-context) , a ruby container (https://www.w3.org/TR/css-ruby-1/#ruby-container) establishes a new ruby formatting context (https://www.w3.org/TR/css-ruby-1/#ruby-formatting-context) , and a block container can establish a new block formatting context and/or a new inline formatting context . See the display property. independent formatting context When a box establishes an independent formatting context (whether that formatting context is of the same type as its parent or not), it essentially creates a new, independent layout environment: except through the sizing of the box itself, the layout of its descendants is (generally) not affected by the rules and contents of the formatting context outside the box, and vice versa. For example, in a block formatting context ,

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

