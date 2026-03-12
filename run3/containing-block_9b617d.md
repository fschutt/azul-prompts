# Spec Paragraph Review: Containing Block — group 3/80

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:9b617d`)

**Source**: 2.1. (from `css-position-3.html`)
**Section ID**: `def-cb`
**Matched keywords**: containing block, initial containing block, viewport, ancestor

> The containing block (https://www.w3.org/TR/css-display-4/#containing-block) is established by the nearest ancestor box that establishes an fixed positioning containing block , with the bounds of the containing block determined identically to the absolute positioning containing block . Note: Properties that can cause a box to establish a fixed positioning containing block include transform (https://www.w3.org/TR/css-transforms-1/#propdef-transform) , will-change (https://www.w3.org/TR/css-will-change-1/#propdef-will-change) , contain (https://www.w3.org/TR/css-contain-2/#propdef-contain) … If no ancestor establishes one, the box’s fixed positioning containing block is the initial fixed containing block : in continuous media (https://www.w3.org/TR/mediaqueries-5/#continuous-media) , the layout viewport (https://www.w3.org/TR/cssom-view-1/#layout-viewport) (whose size matches the dynamic viewport size (https://www.w3.org/TR/css-values-4/#dynamic-viewport-size) ); as a result, fixed boxes do not move when the document is scrolled. Note: In this respect, they are similar to fixed background images (https://www.w3.org/TR/css-backgrounds-3/#background-attachment) ( background-attachment: fixed (https://www.w3.org/TR/css-backgrounds-3/#propdef-background-attachment) ). in paged media (https://www.w3.org/TR/mediaqueries-5/#paged-media) , the page area (https://www.w3.org/TR/css-page-3/#page-area) of each page; fixed positioned boxes (https://www.w3.org/TR/css-display-4/#box) are thus replicated on every page. (They are fixed with respect to the page box only, and are not affected by being seen through a viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) ; as in the case of print preview, for example.) Note: As a result, parts of fixed-positioned boxes that extend outside the layout viewport (https://www.w3.org/TR/cssom-view-1/#layout-viewport) / page area (https://www.w3.org/TR/css-page-3/#page-area) cannot be scrolled to and will not print. The initial fixed containing block is the parent of the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) in the containing block chain (https://www.w3.org/TR/css-display-4/#containing-block-chain) . With no positioning, the containing blocks (C.B.) in the following document: <!DOCTYPE html < html < head

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

