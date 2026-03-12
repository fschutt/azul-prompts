# Spec Paragraph Review: Box Model — group 109/113

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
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

## Spec Paragraph 1 (tag: `box-model:547563`)

**Source**: 4. Invisibility: the visibility property (from `css-display-3.html`)
**Section ID**: `visibility`
**Matched keywords**: border

> Indicates that the box is collapsed , which can cause it to take up less space than otherwise in a formatting-context–specific way. See dynamic row and column effects in tables (https://www.w3.org/TR/CSS2/tables.html#dynamic-effects) [CSS2] and collapsed flex items (https://www.w3.org/TR/css-flexbox-1/#visibility-collapse) in flex layout [CSS-FLEXBOX-1] . In all other cases, however, (i.e. unless otherwise specified) this simply makes the box invisible , just like hidden . Note: Currently, many user agents and/or accessibility tools don’t correctly implement the accessibility implications of visible elements with semantic relationships to invisible elements, so, for example, making parent elements with special roles (such as table rows) invisible while leaving child elements with special roles (such as table cells) visible can be problematic for users of those tools. Authors should avoid creating these situations until the tooling situation improves. Invisible boxes are not rendered (as if they were fully transparent), cannot be interacted with (and behave as if they had pointer-events: none ), are removed from navigation (similar to display: none ), and are also not rendered to speech (except when speak (https://www.w3.org/TR/CSS21/aural.html#propdef-speak) is always (https://www.w3.org/TR/css-speech-1/#valdef-speak-always) [CSS-SPEECH-1] ). However, as with display: contents , their semantic role as a container is not affected, to ensure that any visible descendants are properly interpreted. Note: If speak (https://www.w3.org/TR/CSS21/aural.html#propdef-speak) is always (https://www.w3.org/TR/css-speech-1/#valdef-speak-always) , an otherwise invisible box is rendered to speech, and may be interacted with using non-visual/spatial methods. While temporarily hiding things with display: none is often sufficient, doing so removes the elements from layout entirely, possibly causing unwanted movement or reflow of the page when an element is hidden or shown. visibility: hidden can instead be used to keep the page’s layout stable as something is hidden and displayed. For example, here is a (deliberately simplified) possible implementation of a "spoiler" element that can be revealed by clicking on the hidden text: < p The symbolism earlier in the movie becomes obvious at the end, when it’s revealed that < spoiler-text < span Luke is his own father </ span </ spoiler-text , making the wizard’s cryptic riddles meaningful. < style spoiler-text { border-bottom : 1 px solid ; }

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

