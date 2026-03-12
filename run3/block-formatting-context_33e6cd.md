# Spec Paragraph Review: Block Formatting Context — group 6/69

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:33e6cd`)

**Source**: 3.2. Block Flow Direction: the writing-mode property (from `css-writing-modes-4.html`)
**Section ID**: `block-flow`
**Matched keywords**: block formatting context, vertical

> <style form { writing-mode: vertical-rl; } </style ... <form <p <label 姓名 <input value="艾俐俐" </label <p <label 语言 <select <option English <option français <option فارسی <option 中文 <option 日本語</select </label </form If a box has a different writing-mode value than its parent box (i.e. nearest ancestor without display: contents (https://www.w3.org/TR/CSS21/visuren.html#propdef-display) ): If the box would otherwise become an in-flow (https://www.w3.org/TR/css-display-3/#in-flow) box with a computed display (https://www.w3.org/TR/CSS21/visuren.html#propdef-display) of inline (https://www.w3.org/TR/css-display-3/#valdef-display-inline) , its display computes instead to inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) . If the box is a block container (https://www.w3.org/TR/css-display-3/#block-container) , then it establishes an independent (https://www.w3.org/TR/css-display-3/#independent-formatting-context) block formatting context (https://www.w3.org/TR/css-display-3/#block-formatting-context) . More generally, if its specified inner display type (https://www.w3.org/TR/css-display-3/#inner-display-type) is flow (https://www.w3.org/TR/css-display-3/#valdef-display-flow) , then its computed inner display type becomes flow-root (https://www.w3.org/TR/css-display-3/#valdef-display-flow-root) . [CSS-DISPLAY-3] As all other inherited CSS properties do, the writing-mode property inherits to SVG elements inlined (rather than linked) into the source document. This could cause unintentional side effects when, for example, an SVG image designed only for horizontal flow was embedded into a vertical flow document. Authors can prevent this from happening by adding the following rule: svg { writing-mode: initial; } 3.2.1. Obsolete SVG1.1 writing-mode Values SVG1.1 [SVG11] defines some additional values: lr , lr-tb , rl , rl-tb , tb , and tb-rl . These values are obsolete in any context except SVG1 documents and are therefore optional for non-SVG UAs. 3.2.1.1. Supporting SVG1.1 writing-mode values in CSS syntax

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

