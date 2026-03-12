# Spec Paragraph Review: Box Model — group 48/113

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

## Spec Paragraph 1 (tag: `box-model:206c07`)

**Source**: Issues Index (from `css-inline-3.html`)
**Section ID**: `issues-index`
**Matched keywords**: margin, padding, border

> "valdef-baseline-shift-percentage": {"dfnID":"valdef-baseline-shift-percentage","dfnText":" ","external":false,"refSections":[],"url":"#valdef-baseline-shift-percentage"}, "valdef-baseline-shift-sub": {"dfnID":"valdef-baseline-shift-sub","dfnText":"sub","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-shift-sub"}],"title":"4.2.3. \nPost-Alignment Shift: the baseline-shift longhand"}],"url":"#valdef-baseline-shift-sub"}, "valdef-baseline-shift-super": {"dfnID":"valdef-baseline-shift-super","dfnText":"super","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-shift-super"}],"title":"4.2.3. \nPost-Alignment Shift: the baseline-shift longhand"}],"url":"#valdef-baseline-shift-super"}, "valdef-baseline-shift-top": {"dfnID":"valdef-baseline-shift-top","dfnText":"top","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-shift-top"}],"title":"4.2. \nTransverse Box Alignment: the vertical-align property"},{"refs":[{"id":"ref-for-valdef-baseline-shift-top\u2460"}],"title":"4.2.3. \nPost-Alignment Shift: the baseline-shift longhand"}],"url":"#valdef-baseline-shift-top"}, "valdef-baseline-source-auto": {"dfnID":"valdef-baseline-source-auto","dfnText":"auto","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-source-auto"}],"title":"4.2. \nTransverse Box Alignment: the vertical-align property"}],"url":"#valdef-baseline-source-auto"}, "valdef-baseline-source-first": {"dfnID":"valdef-baseline-source-first","dfnText":"first","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-source-first"}],"title":"4.2. \nTransverse Box Alignment: the vertical-align property"}],"url":"#valdef-baseline-source-first"}, "valdef-baseline-source-last": {"dfnID":"valdef-baseline-source-last","dfnText":"last","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-baseline-source-last"}],"title":"4.2. \nTransverse Box Alignment: the vertical-align property"}],"url":"#valdef-baseline-source-last"}, "valdef-dominant-baseline-alphabetic": {"dfnID":"valdef-dominant-baseline-alphabetic","dfnText":"alphabetic","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-dominant-baseline-alphabetic"}],"title":"4.1. \nDominant Baselines: the dominant-baseline property"}],"url":"#valdef-dominant-baseline-alphabetic"}, "valdef-dominant-baseline-auto": {"dfnID":"valdef-dominant-baseline-auto","dfnText":"auto","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-dominant-baseline-auto"}],"title":"\nChanges"}],"url":"#valdef-dominant-baseline-auto"}, "valdef-dominant-baseline-central": {"dfnID":"valdef-dominant-baseline-central","dfnText":"central","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-dominant-baseline-central"},{"id":"ref-for-valdef-dominant-baseline-central\u2460"},{"id":"ref-for-valdef-dominant-baseline-central\u2461"}],"title":"4.1. \nDominant Baselines: the dominant-baseline property"}],"url":"#valdef-dominant-baseline-central"}, "valdef-dominant-baseline-hanging": {"dfnID":"valdef-dominant-baseline-hanging","dfnText":"hanging","external":false,"refSections":[],"url":"#valdef-dominant-baseline-hanging"}, "valdef-dominant-baseline-ideographic": {"dfnID":"valdef-dominant-baseline-ideographic","dfnText":"ideographic","external":false,"refSections":[],"url":"#valdef-dominant-baseline-ideographic"}, "valdef-dominant-baseline-mathematical": {"dfnID":"valdef-dominant-baseline-mathematical","dfnText":"mathematical","external":false,"refSections":[],"url":"#valdef-dominant-baseline-mathematical"}, "valdef-dominant-baseline-middle": {"dfnID":"valdef-dominant-baseline-middle","dfnText":"middle","external":false,"refSections":[],"url":"#valdef-dominant-baseline-middle"}, "valdef-dominant-baseline-text-bottom": {"dfnID":"valdef-dominant-baseline-text-bottom","dfnText":"text-bottom","external":false,"refSections":[],"url":"#valdef-dominant-baseline-text-bottom"}, "valdef-dominant-baseline-text-top": {"dfnID":"valdef-dominant-baseline-text-top","dfnText":"text-top","external":false,"refSections":[],"url":"#valdef-dominant-baseline-text-top"}, "valdef-initial-letter-align-alphabetic": {"dfnID":"valdef-initial-letter-align-alphabetic","dfnText":"alphabetic","external":false,"refSections":[],"url":"#valdef-initial-letter-align-alphabetic"}, "valdef-initial-letter-align-border-box": {"dfnID":"valdef-initial-letter-align-border-box","dfnText":"border-box","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-initial-letter-align-border-box"},{"id":"ref-for-valdef-initial-letter-align-border-box\u2460"}],"title":"7.4. \nAlignment of Initial Letters: the initial-letter-align property"},{"refs":[{"id":"ref-for-valdef-initial-letter-align-border-box\u2461"}],"title":"7.5.2. \nMargins, Borders, and Padding"},{"refs":[{"id":"ref-for-valdef-initial-letter-align-border-box\u2462"}],"title":"7.5.5. \nSizing the Initial Letter Box"}],"url":"#valdef-initial-letter-align-border-box"}, "valdef-initial-letter-align-hanging": {"dfnID":"valdef-initial-letter-align-hanging","dfnText":"hanging","external":false,"refSections":[],"url":"#valdef-initial-letter-align-hanging"},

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

