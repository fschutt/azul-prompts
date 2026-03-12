# Spec Paragraph Review: Display Contents — group 6/41

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Display Contents** (id: `display-contents`): display: contents — element generates no box, children promoted

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2352 lines)

## Spec Paragraph 1 (tag: `display-contents:2f80e6`)

**Source**: SVG Elements (from `css-display-3.html`)
**Section ID**: `unbox-svg`
**Matched keywords**: display: contents, contents

> Similarly, if hoisting would convert the children from non-rendered elements (https://www.w3.org/TR/SVG2/render.html#TermNonRenderedElement) (e.g., a shape inside a pattern (https://www.w3.org/TR/SVG2/pservers.html#elementdef-pattern) or symbol (https://www.w3.org/TR/SVG2/struct.html#elementdef-symbol) ) to rendered elements (https://www.w3.org/TR/SVG2/render.html#TermRenderedElement) (e.g., a shape that is a direct child of the svg (https://www.w3.org/TR/SVG2/struct.html#elementdef-svg) ), that is an invalid change of rendering context. Never-rendered container elements therefore cannot be "un-boxed" by display: contents .

## Spec Paragraph 2 (tag: `display-contents:18e3f2`)

**Source**: SVG Elements (from `css-display-3.html`)
**Section ID**: `unbox-svg`
**Matched keywords**: display: contents, contents

> For example, text content and text formatting elements in SVG require a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) element context; if you remove a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) , its child text content and elements are no longer valid. For that reason, display: contents on text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) prevents the entire text element from being rendered. In contrast, any valid content inside a tspan (https://www.w3.org/TR/SVG2/text.html#elementdef-tspan) or textPath (https://www.w3.org/TR/SVG2/text.html#elementdef-textPath) is also valid content inside the parent text formatting context, so the hoisting behavior applies for these elements.

## Spec Paragraph 3 (tag: `display-contents:852a59`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: display: contents, contents

> The order in which boxes or content occurs in the document (which can be different from the order in which it appears for rendering). For the purpose of determining the relative order of pseudo-elements, the box-tree order is used, see CSS Pseudo-Elements 4 § 4 Tree-Abiding Pseudo-elements (https://www.w3.org/TR/css-pseudo-4/#treelike) . See [CSS2] Chapter 9 (https://www.w3.org/TR/CSS2/visuren.html) for a fuller definition of these terms. Appendix B: Effects of display: contents on Unusual Elements This section is (currently) non-normative. Some elements aren’t rendered purely by CSS box concepts; for example, replaced elements (such as img ), many form controls (such as input ), and SVG elements. This appendix defines how they interact with display: contents . HTML Elements br wbr meter progress canvas embed object audio iframe img video frame frameset input textarea select display: contents computes to display: none . legend

**Full spec**: https://www.w3.org/TR/css-display-3/#valdef-display-contents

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

