# Spec Paragraph Review: Box Model — group 3/113

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (491 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/spacing.rs` (705 lines)

## Relevant Types

- `css/src/props/layout/spacing.rs:25` — struct LayoutPaddingTop
- `css/src/props/layout/spacing.rs:46` — struct LayoutPaddingRight
- `css/src/props/layout/spacing.rs:67` — struct LayoutPaddingBottom
- `css/src/props/layout/spacing.rs:88` — struct LayoutPaddingLeft
- `css/src/props/layout/spacing.rs:109` — struct LayoutPaddingInlineStart
- `css/src/props/layout/spacing.rs:130` — struct LayoutPaddingInlineEnd
- `css/src/props/layout/spacing.rs:151` — struct LayoutMarginTop
- `css/src/props/layout/spacing.rs:172` — struct LayoutMarginRight
- `css/src/props/layout/spacing.rs:193` — struct LayoutMarginBottom
- `css/src/props/layout/spacing.rs:214` — struct LayoutMarginLeft
- `css/src/props/layout/spacing.rs:235` — struct LayoutColumnGap
- `css/src/props/layout/spacing.rs:256` — struct LayoutRowGap
- `css/src/props/layout/spacing.rs:339` — struct LayoutPadding
- `css/src/props/layout/spacing.rs:468` — struct LayoutMargin

## Spec Paragraph 1 (tag: `box-model:70a0a4`)

**Source**: 4.1. (from `css-overflow-3.html`)
**Section ID**: `scrollbar-sizing`
**Matched keywords**: padding edge, border edge, margin, padding, border

> < style article { background : top right no-repeat url ( circle.png ); position : relative ; overflow : auto ; } aside { position : absolute ; top : 0 ; right : 0 ; } </ style < article < aside × </ aside </ article If no scrollbars are present on <article , they will both coincide in the top right padding edge corner. However, if scrollbars are present then <aside will be completely visible, on the right padding-box edge adjacent to the scrollbars; whereas the background image will be tucked underneath the scrollbars, in the top right corner of the scrollbar-extended background positioning area (https://www.w3.org/TR/css-backgrounds-3/#background-positioning-area) . When the box is intrinsically sized, this reserved space is added to the size of its contents. It is otherwise subtracted from space allotted to the content area (https://www.w3.org/TR/css-box-4/#content-area) . To the extent that the presence of scrollbars can affect sizing, UAs must start with the assumption that no scrollbars are needed, and recalculate sizes if it turns out they are. In the following document fragment, the outer <article has height: auto (https://www.w3.org/TR/css-sizing-3/#propdef-height) , but max-height: 5em (https://www.w3.org/TR/css-sizing-3/#propdef-max-height) . The inner <section has large margins and would normally just fit: ... article { overflow: auto; max-height: 5em; width: max-content; } section { margin: 2em; line-height: 1 } ... < article < section This section has big margins. </ section </ article If we assumed that <article needed scrollbars, then the height of <section , including the single line of text and twice 2em of margins, adds up to 5em plus a scrollbar. Since that is greater than 5em, the maximum allowed height, it seems we made the right assumption and d1 indeed needs scrollbars. However, we should have started by assuming that no scrollbars are needed. In that case the content height of <article is exactly the maximum height of 5em, proving that the assumption was correct and <article indeed should not have scrollbars. 4.2. Reserving space for the scrollbar: the scrollbar-gutter property The space between the inner border edge and the outer padding edge which user agents may reserve to display the scrollbar is called the scrollbar gutter . The scrollbar-gutter property gives control to the author over the presence of scrollbar gutters separately from the ability to control the presence of scrollbars provided by the overflow property. Name: scrollbar-gutter Value: (https://www.w3.org/TR/css-values/#value-defs)

## Spec Paragraph 2 (tag: `box-model:45b5fb`)

**Source**: 3.4. (from `css-overflow-3.html`)
**Section ID**: `smooth-scrolling`
**Matched keywords**: padding edge, border edge, margin, padding, border

> The scroll container is scrolled in an instant (https://www.w3.org/TR/cssom-view-1/#concept-instant-scroll) fashion. smooth The scroll container is scrolled in a smooth (https://www.w3.org/TR/cssom-view-1/#concept-smooth-scroll) fashion using a user-agent-defined timing function over a user-agent-defined period of time. User agents should follow platform conventions, if any. User agents may ignore this property. 4. Scrollbars and Layout 4.1. Scrollbar Contributions to Sizing When reserving space for a scrollbar placed at the edge of an element’s box, the reserved space is inserted between the inner border edge and the outer padding edge. For the purpose of the background positioning area (https://www.w3.org/TR/css-backgrounds-3/#background-positioning-area) and background painting area (https://www.w3.org/TR/css-backgrounds-3/#background-painting-area) however, this reserved space is considered to be part of the padding box (https://www.w3.org/TR/css-box-4/#padding-box) . In the following document fragment, both an absolutely-positioned element and a background image are positioned to the top right of the box. < style article { background : top right no-repeat url ( circle.png ); position : relative ; overflow : auto ; } aside { position : absolute ; top : 0 ; right : 0 ; } </ style < article < aside × </ aside </ article If no scrollbars are present on <article , they will both coincide in the top right padding edge corner. However, if scrollbars are present then <aside will be completely visible, on the right padding-box edge adjacent to the scrollbars; whereas the background image will be tucked underneath the scrollbars, in the top right corner of the scrollbar-extended background positioning area (https://www.w3.org/TR/css-backgrounds-3/#background-positioning-area) . When the box is intrinsically sized, this reserved space is added to the size of its contents. It is otherwise subtracted from space allotted to the content area (https://www.w3.org/TR/css-box-4/#content-area) . To the extent that the presence of scrollbars can affect sizing, UAs must start with the assumption that no scrollbars are needed, and recalculate sizes if it turns out they are. In the following document fragment, the outer <article has height: auto (https://www.w3.org/TR/css-sizing-3/#propdef-height) , but max-height: 5em (https://www.w3.org/TR/css-sizing-3/#propdef-max-height) . The inner <section has large margins and would normally just fit: ... article { overflow: auto; max-height: 5em; width: max-content; } section { margin: 2em; line-height: 1 } ... < article

## Spec Paragraph 3 (tag: `box-model:c1b0b2`)

**Source**: 4.1. (from `css-overflow-3.html`)
**Section ID**: `scrollbar-sizing`
**Matched keywords**: padding edge, border edge, margin, padding, border

> ... article { overflow: auto; max-height: 5em; width: max-content; } section { margin: 2em; line-height: 1 } ... < article < section This section has big margins. </ section </ article If we assumed that <article needed scrollbars, then the height of <section , including the single line of text and twice 2em of margins, adds up to 5em plus a scrollbar. Since that is greater than 5em, the maximum allowed height, it seems we made the right assumption and d1 indeed needs scrollbars. However, we should have started by assuming that no scrollbars are needed. In that case the content height of <article is exactly the maximum height of 5em, proving that the assumption was correct and <article indeed should not have scrollbars. 4.2. Reserving space for the scrollbar: the scrollbar-gutter property The space between the inner border edge and the outer padding edge which user agents may reserve to display the scrollbar is called the scrollbar gutter . The scrollbar-gutter property gives control to the author over the presence of scrollbar gutters separately from the ability to control the presence of scrollbars provided by the overflow property. Name: scrollbar-gutter Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) stable && (https://www.w3.org/TR/css-values-4/#comb-all) both-edges ? (https://www.w3.org/TR/css-values-4/#mult-opt) Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) scroll containers Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) n/a Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword(s) Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property affects the presence of scrollbar gutters placed at the inline start (https://www.w3.org/TR/css-writing-modes-4/#inline-start) edge or inline end (https://www.w3.org/TR/css-writing-modes-4/#inline-end) edge of the box. The presence of a scrollbar gutter at the block start (https://www.w3.org/TR/css-writing-modes-4/#block-start) edge and block end (https://www.w3.org/TR/css-writing-modes-4/#block-end) edge of the box cannot be controlled in this level, and is determined the same way as the presence of scrollbar gutters placed at the inline start (https://www.w3.org/TR/css-writing-modes-4/#inline-start) edge or inline end (https://www.w3.org/TR/css-writing-modes-4/#inline-end) edge of the box

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

