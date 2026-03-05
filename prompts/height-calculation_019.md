# Spec Paragraph Review: Height Calculation — paragraph 19/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 9.5.2 Controlling flow next to floats: (from `css22-visuren.html`)
**Matched keywords**: height, margin-top, margin-bottom

> <p style=" margin-bottom: 4em " First paragraph. <p style=" float: left; height: 2em; margin: 0 " Floating paragraph. <p style=" clear: left; margin-top: 3em " Last paragraph. Explanation: Without the 'clear', the first and last paragraphs' margins would collapse and the last paragraph's top border edge would be flush with the top of the floating paragraph. But the 'clear' requires the top border edge to be below the float, i.e., 2em lower. This means that clearance must be introduced. Accordingly, the margins no longer collapse and the amount of clearance is set so that clearance + margin-top = 2em, i.e., clearance = 2em - margin-top = 2em - 3em = -1em. When the property is set on floating elements, it results in a modification of the rules for positioning the float. An extra constraint (#10) is added: The top outer edge of the float must be below the bottom outer edge of all earlier left-floating boxes (in the case of 'clear: left'), or all earlier right-floating boxes (in the case of 'clear: right'), or both ('clear: both'). Note. This property applied to all elements in CSS1 . Implementations may therefore have supported this property on all elements. In CSS2 and CSS 2.2 the 'clear' property only applies to block-level elements. Therefore authors should only use this property on block-level elements. If an implementation does support clear on inline elements, rather than setting a clearance as explained above, the implementation should force a break and effectively insert one or more empty line boxes (or shifting the new line box downward as described in section 9.5 ) to move the top of the cleared inline's line box to below the respective floating box(es). 9.6 Absolute positioning In the absolute positioning model, a box is explicitly offset with respect to its containing block. It is removed from the normal flow entirely (it has no impact on later siblings). An absolutely positioned box establishes a new containing block for normal flow children and absolutely (but not fixed) positioned descendants. However, the contents of an absolutely positioned element do not flow around any other boxes. They may obscure the contents of another box (or be obscured themselves), depending on the stack levels of the overlapping boxes. References in this specification to an absolutely positioned element (or its box) imply that the element's 'position' property has the value 'absolute' or 'fixed'. 9.6.1 Fixed positioning Fixed positioning is a subcategory of absolute positioning. The only difference is that for a fixed positioned box, the containing block is established by the viewport . For continuous media , fixed boxes do not move when the document is scrolled. In this respect, they are similar to fixed background images . For paged media , boxes with fixed positions are repeated on every page. This is useful for placing, for instance, a signature at the bottom of each page. Boxes with fixed position that are larger than the page area are clipped. Parts of the fixed position box that are not visible in the initial containing block will not print. Authors may use fixed positioning to create frame-like presentations. Consider the following frame layout: [D] This might be achieved with the following HTML document and style rules: <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>A frame document with CSS</TITLE> <STYLE type="text/css" media="screen"> BODY { height: 8.5in } /* Required for percentage heights below */ #header { position: fixed; width: 100%; height: 15%; top: 0; right: 0; bottom: auto; left: 0; } #sidebar { position: fixed; width: 10em; height: auto; top: 15%; right: auto;

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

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

