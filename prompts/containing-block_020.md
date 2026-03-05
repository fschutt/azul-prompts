# Spec Paragraph Review: Containing Block — paragraph 20/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: 9 Visual formatting model (from `css22-visuren.html`)
**Matched keywords**: containing block, initial containing block, viewport

> 9.4.2 Inline formatting contexts 9.4.3 Relative positioning 9.5 Floats 9.5.1 Positioning the float: the 'float' property 9.5.2 Controlling flow next to floats: the 'clear' property 9.6 Absolute positioning 9.6.1 Fixed positioning 9.7 Relationships between 'display', 'position', and 'float' 9.8 Comparison of normal flow, floats, and absolute positioning 9.8.1 Normal flow 9.8.2 Relative positioning 9.8.3 Floating a box 9.8.4 Absolute positioning 9.9 Layered presentation 9.9.1 Specifying the stack level: the 'z-index' property 9.10 Text direction: the 'direction' and 'unicode-bidi' properties 9.1 Introduction to the visual formatting model This chapter and the next describe the visual formatting model : how user agents process the document tree for visual media . In the visual formatting model, each element in the document tree generates zero or more boxes according to the box model . The layout of these boxes is governed by: box dimensions and type . positioning scheme (normal flow, float, and absolute positioning). relationships between elements in the document tree. external information (e.g., viewport size, intrinsic dimensions of images, etc.). The properties defined in this chapter and the next apply to both continuous media and paged media . However, the meanings of the margin properties vary when applied to paged media (see the page model for details). The visual formatting model does not specify all aspects of formatting (e.g., it does not specify a letter-spacing algorithm). Conforming user agents may behave differently for those formatting issues not covered by this specification. 9.1.1 The viewport User agents for continuous media generally offer users a viewport (a window or other viewing area on the screen) through which users consult a document. User agents may change the document's layout when the viewport is resized (see the initial containing block ). When the viewport is smaller than the area of the canvas on which the document is rendered, the user agent should offer a scrolling mechanism. There is at most one viewport per canvas , but user agents may render to more than one canvas (i.e., provide different views of the same document). 9.1.2 Containing blocks In CSS 2.2, many box positions and sizes are calculated with respect to the edges of a rectangular box called a containing block . In general, generated boxes act as containing blocks for descendant boxes; we say that a box "establishes" the containing block for its

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

