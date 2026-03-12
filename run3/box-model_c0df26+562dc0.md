# Spec Paragraph Review: Box Model — group 69/113

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `box-model:c0df26`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: margin edge, margin

> For each line of text impacted by the initial letter , the line box adjacent to the initial letter starts at the start (https://www.w3.org/TR/css-writing-modes-4/#start) -most point that does not overlap the initial letter ’s glyph outline. If the value of shape-outside is not none (https://www.w3.org/TR/css-shapes-1/#valdef-shape-outside-none) , shape-outside is used instead of the glyph outline. In both cases, shape-margin (https://www.w3.org/TR/css-shapes-1/#propdef-shape-margin) is applied to expand the outline, and the resulting outline is clipped by the initial letter ’s margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) . Note: This value is at-risk. grid This value is the same as none , except that the exclusion area of the impacted lines is increased as necessary for its end-edge to land on the character grid, i.e. to be a multiple of ( 1ic + letter-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-letter-spacing) ) as computed on the containing block. The justify-self (https://www.w3.org/TR/css-align-3/#propdef-justify-self) property can then be used to align the initial letter box within the exclusion area. Diagram of Japanese initial letter in vertical writing mode Note: In this example, the exclusion area for the drop initial is larger than its glyph in order to preserve inline-axis alignment. Note: This value is also at-risk. <length (https://www.w3.org/TR/css-values-4/#length-value) <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) This value behaves the same as first (https://www.w3.org/TR/css-values-4/#percentage-value) except that the adjustment to the first line is given explicitly instead of being inferred from the glyph shape. (https://www.w3.org/TR/css-values-4/#length-value) This really needs font-relative lengths to be relative to the used size. Note: This value exists because it is easier to implement. Authors are encouraged to use the first value and to set margins to control spacing, and to use this as a fallback for glyph detection if necessary. In the following example, UAs that support first will use the glyph outline plus the specified margin in order to place the first line, whereas UAs that only support <length (https://www.w3.org/TR/css-values-4/#length-value) or <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) values

## Spec Paragraph 2 (tag: `box-model:562dc0`)

**Source**: 6.4. Inline Box Drawing Height: the inline-sizing property (from `css-inline-3.html`)
**Section ID**: `line-fill`
**Matched keywords**: margin edge, margin

> Once the line box has been sized and its contents positioned as for normal , the inline box (https://www.w3.org/TR/css-display-3/#inline-box) ’s box edges (https://www.w3.org/TR/css-box-4/#box-box-edge) are shifted such that its over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) coincide with the corresponding line box ’s edges, stretching the inline box ’s inner (https://www.w3.org/TR/css-sizing-3/#inner-size) logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) so that its block-axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) outer size (https://www.w3.org/TR/css-sizing-3/#outer-size) fills the line box . (The sizes and positions of its in-flow (https://www.w3.org/TR/css-display-3/#in-flow) contents are not affected.) Note: The height (https://www.w3.org/TR/css-sizing-3/#propdef-height) property does not apply to inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) . Note: The line-height has no impact on the size of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) , it only affects its contribution to the logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) of its line box . 7. Initial Letters The editors would appreciate any examples of drop initials in non-western scripts, especially Indic scripts. 7.1. An Introduction to Initial Letters This section is non-normative. Large, decorative letters have been used to start new sections of text since before the invention of printing. In fact, their use predates lowercase letters entirely. 7.1.1. Drop Initial A dropped initial (or “drop cap”) is a larger-than-usual letter at the start of a paragraph, with a baseline at least one line lower than the first baseline of the paragraph. The size of the drop initial is usually indicated by how many lines it occupies. Two- and three-line drop initials are very common. Three-line drop initial with E acute. Since the cap-height of the drop initial aligns with the cap-height of the main text, the accent extends above the paragraph. The exact size and position of a dropped initial depends on the alignment of its glyph. Reference points on the drop cap must align precisely with reference points in the text. The alignment constraints for drop initials depend on the writing system.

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

