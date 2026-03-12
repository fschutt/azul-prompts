# Spec Paragraph Review: Overflow — group 3/144

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Overflow** (id: `overflow`): Overflow clipping, scrolling, and BFC establishment

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/overflow.rs` (345 lines)

## Relevant Types

- `css/src/props/layout/overflow.rs:13` — enum LayoutOverflow
- `css/src/props/layout/overflow.rs:149` — enum StyleScrollbarGutter
- `css/src/props/layout/overflow.rs:236` — struct StyleOverflowClipMargin

## Spec Paragraph 1 (tag: `overflow:7e8036`)

**Source**: 4.2. (from `css-overflow-3.html`)
**Section ID**: `scrollbar-gutter-property`
**Matched keywords**: overflow, visible, hidden, scroll, auto, clip, scrollbar

> If a scrollbar gutter would be present on one of the inline start edge or the inline end edge of the box, another scrollbar gutter must be present on the opposite edge as well. When the scrollbar gutter is present but the scrollbar is not, or the scrollbar is transparent or otherwise does not fully obscure the scrollbar gutter , the background of the scrollbar gutter must be painted as an extension of the padding. As for the overflow property, when scrollbar-gutter is set on the root element, the user agent must apply it to the viewport instead, and the used value on the root element itself is scrollbar-gutter: auto . However, unlike the overflow property, the user agent must not propagate scrollbar-gutter from the HTML body element. Note: The following table summarizes the interaction of overflow and scrollbar-gutter showing in which case space is reserved for a classic scrollbar ’s scrollbar gutter . Should a classic scrollbar ’s scrollbar gutter be present? overflow scrollbar-gutter Overflowing Not overflowing scroll auto yes yes stable yes yes auto auto yes stable yes yes hidden auto stable yes yes visible , clip auto

## Spec Paragraph 2 (tag: `overflow:546eac`)

**Source**: 3.1. (from `css-overflow-3.html`)
**Section ID**: `overflow-control`
**Matched keywords**: overflow, visible, hidden, scroll, auto, clip, scrollbar

> This value indicates that the content is clipped to the padding box (https://www.w3.org/TR/css-box-4/#padding-box) , but can be scrolled into view (and therefore the box is a scroll container ). Furthermore, if the user agent uses a scrolling mechanism that is visible on the screen (such as a scroll bar or a panner), that mechanism should be displayed whether or not any of its content is clipped. This avoids any problem with scrollbars appearing and disappearing in a dynamic environment. When the target medium is print , overflowing content may be printed; it is not defined where it may be printed. auto Like scroll when the box has scrollable overflow ; like hidden otherwise. Thus, if the user agent uses a scrolling mechanism that is visible on the screen (such as a scroll bar or a panner), that mechanism will only be displayed if there is overflow. The scroll , auto , and hidden values are known as the scrollable values of overflow . The visible and clip values are known as the non-scrollable values . The visible / clip values of overflow compute to auto / hidden (respectively) if one of overflow-x or overflow-y is neither visible nor clip . On replaced elements (https://www.w3.org/TR/css-display-4/#replaced-element) , a computed (https://www.w3.org/TR/css-cascade-5/#computed-value) hidden value further resolves to a used value (https://www.w3.org/TR/css-cascade-5/#used-value) of clip . If the computed value of overflow on a block box (https://www.w3.org/TR/css-display-4/#block-box) is neither visible nor clip nor a combination thereof, it establishes an independent formatting context (https://www.w3.org/TR/css-display-4/#establish-an-independent-formatting-context) for its contents.

## Spec Paragraph 3 (tag: `overflow:d1f602`)

**Source**: Informative References (from `css-overflow-3.html`)
**Section ID**: `informative`
**Matched keywords**: overflow, visible, hidden, scroll, auto, clip, scrollbar

> Dean Jackson; et al. Media Queries Level 5 (https://www.w3.org/TR/mediaqueries-5/) . 18 December 2021. WD. URL: https://www.w3.org/TR/mediaqueries-5/ (https://www.w3.org/TR/mediaqueries-5/) Property Index Name Value Initial Applies to Inh. %ages Anim­ation type Canonical order Com­puted value Logical property group overflow <'overflow-block' {1,2} visible block containers [CSS2], flex containers [CSS3-FLEXBOX], and grid containers [CSS3-GRID-LAYOUT] no N/A discrete per grammar see individual properties overflow-block visible | hidden | clip | scroll | auto visible block containers [CSS2], flex containers [CSS3-FLEXBOX], grid containers [CSS3-GRID-LAYOUT] no N/A discrete per grammar usually specified value, but see text overflow overflow-clip-margin <visual-box || <length [0,∞] 0px boxes to which overflow applies no n/a per computed value if the <visual-box values match; otherwise discrete per grammar the computed <length and a <visual-box keyword overflow-inline visible | hidden | clip | scroll | auto visible block containers [CSS2], flex containers [CSS3-FLEXBOX], grid containers [CSS3-GRID-LAYOUT] no N/A discrete per grammar usually specified value, but see text overflow overflow-x visible | hidden | clip | scroll | auto visible block containers [CSS2], flex containers [CSS3-FLEXBOX], grid containers [CSS3-GRID-LAYOUT] no N/A discrete per grammar usually specified value, but see text overflow overflow-y visible | hidden | clip | scroll | auto visible block containers [CSS2], flex containers [CSS3-FLEXBOX], grid containers [CSS3-GRID-LAYOUT] no N/A discrete per grammar usually specified value, but see text overflow scroll-behavior auto | smooth auto scroll containers no n/a not animatable per grammar specified value scrollbar-gutter auto | stable && both-edges? auto scroll containers no n/a discrete per grammar specified keyword(s) text-overflow clip | ellipsis clip block containers no N/A discrete per grammar specified keyword Issues Index Is this description of handling transforms sufficiently accurate? ↵

**Full spec**: https://www.w3.org/TR/CSS22/visufx.html, https://www.w3.org/TR/css-overflow-3/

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

