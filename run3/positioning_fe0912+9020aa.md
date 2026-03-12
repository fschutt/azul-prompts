# Spec Paragraph Review: Positioning — group 23/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:fe0912`)

**Source**: 9.5.2 Controlling flow next to floats: (from `css22-visuren.html`)
**Matched keywords**: position, absolute, fixed, positioned element, offset

> Example 1. Assume (for the sake of simplicity), that we have just three boxes, in this order: block B1 with a bottom margin of M1 (B1 has no children and no padding or border), floating block F with a height H, and block B2 with a top margin of M2 (no padding or border, no children). B2 has 'clear' set to 'both'. We also assume B2 is not empty. Without considering the 'clear' property on B2, we have the situation in the diagram below. The margins of B1 and B2 collapse. Let's say the bottom border edge of B1 is at y = 0, then the top of F is at y = M1, the top border edge of B2 is at y = max(M1,M2), and the bottom of F is at y = M1 + H. We also assume that B2 is not below F, i.e., we are in the situation described in the spec where we need to add clearance. That means: max(M1,M2) < M1 + H We need to compute clearance C twice, C1 and C2, and keep the greater of the two: C = max(C1,C2). The first way is to put the top of B2 flush with the bottom of F, i.e., at y = M1 + H. That means, because the margins no longer collapse with a clearance between them: bottom of F = top border edge of B2 &#8660; M1 + H = M1 + C1 + M2 &#8660; C1 = M1 + H - M1 - M2 = H - M2 The second computation is to keep the top of B2 where it is, i.e., at y = max(M1,M2). That means: max(M1,M2) = M1 + C2 + M2 &#8660; C2 = max(M1,M2) - M1 - M2 We assumed that max(M1,M2) < M1 + H, which implies C2 = max(M1,M2) - M1 - M2 < M1 + H - M1 - M2 = H - M2 &#8658; C2 < H - M2 And, as C1 = H - M2, it follows that C2 < C1 and hence C = max(C1,C2) = C1 Example(s): Example 2. An example of negative clearance is this situation, in which the clearance is -1em. (Assume none of the elements have borders or padding): <p style=" margin-bottom: 4em " First paragraph. <p style=" float: left; height: 2em; margin: 0 " Floating paragraph. <p style=" clear: left; margin-top: 3em " Last paragraph. Explanation: Without the 'clear', the first and last paragraphs' margins would collapse and the last paragraph's top border edge would be flush with the top of the floating paragraph. But the 'clear' requires the top border edge to be below the float, i.e., 2em lower. This means that clearance must be introduced. Accordingly, the margins no longer collapse and the amount of clearance is set so that clearance + margin-top = 2em, i.e., clearance = 2em - margin-top = 2em - 3em = -1em. When the property is set on floating elements, it results in a modification of the rules for positioning the float. An extra constraint (#10) is added: The top outer edge of the float must be below the bottom outer edge of all earlier left-floating boxes (in the case of 'clear: left'), or all earlier right-floating boxes (in the case of 'clear: right'), or both ('clear: both'). Note. This property applied to all elements in CSS1 (https://www.w3.org/TR/REC-CSS1/#clear) . Implementations may therefore have supported this property on all elements. In CSS2 and CSS 2.2 the 'clear' property only applies to block-level elements. Therefore authors should only use this property on block-level elements. If an implementation does support clear on inline elements, rather than setting a clearance as explained above, the implementation should force a break and effectively insert one or more empty line boxes (or shifting the new line box downward as described in section 9.5 ) to move the top of the cleared inline's line box to below the respective floating box(es). 9.6 Absolute positioning In the absolute positioning model, a box is explicitly offset with respect to its containing block. It is removed from the normal flow entirely (it has no impact on later siblings). An absolutely positioned box establishes a new containing block for normal flow children and absolutely (but not fixed) positioned descendants. However, the contents of an absolutely positioned element do not flow around any other boxes. They

## Spec Paragraph 2 (tag: `positioning:9020aa`)

**Source**: 9.6 Absolute positioning (from `css22-visuren.html`)
**Matched keywords**: position, absolute, fixed, positioned element

> References in this specification to an absolutely positioned element (or its box) imply that the element's 'position' property has the value 'absolute' or 'fixed'.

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

