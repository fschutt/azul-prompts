# Spec Paragraph Review: Display Contents — group 8/41

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Display Contents** (id: `display-contents`): display: contents — element generates no box, children promoted

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2352 lines)

## Spec Paragraph 1 (tag: `display-contents:c8f6e5`)

**Source**: SVG Elements (from `css-display-3.html`)
**Section ID**: `unbox-svg`
**Matched keywords**: display: contents, contents

> display: contents computes to display: none . All other SVG container elements (https://www.w3.org/TR/SVG2/struct.html#container-element) that are also renderable elements (https://www.w3.org/TR/SVG2/render.html#TermRenderableElement) SVG text content child elements use (https://www.w3.org/TR/SVG2/struct.html#elementdef-use) display: contents strips the element from the formatting tree, and hoists its contents up to display in its place. These contents include the shadow-DOM content for use (https://www.w3.org/TR/SVG2/struct.html#elementdef-use) . any other SVG elements display: contents computes to display: none . The intention here is that the display: none behavior applies whenever the "rendering context" inside the element is different than the context outside of it. If the element’s child elements would not be valid children of the element’s parent, you cannot simply hoist them up the formatting tree. For example, text content and text formatting elements in SVG require a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) element context; if you remove a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) , its child text content and elements are no longer valid. For that reason, display: contents on text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) prevents the entire text element from being rendered. In contrast, any valid content inside a tspan (https://www.w3.org/TR/SVG2/text.html#elementdef-tspan) or textPath (https://www.w3.org/TR/SVG2/text.html#elementdef-textPath) is also valid content inside the parent text formatting context, so the hoisting behavior applies for these elements. Similarly, if hoisting would convert the children from non-rendered elements (https://www.w3.org/TR/SVG2/render.html#TermNonRenderedElement) (e.g., a shape inside a pattern (https://www.w3.org/TR/SVG2/pservers.html#elementdef-pattern) or symbol (https://www.w3.org/TR/SVG2/struct.html#elementdef-symbol) ) to rendered elements (https://www.w3.org/TR/SVG2/render.html#TermRenderedElement) (e.g., a shape that is a direct child of the svg (https://www.w3.org/TR/SVG2/struct.html#elementdef-svg) ), that is an invalid change of rendering context. Never-rendered container elements therefore cannot be "un-boxed" by display: contents . When an element is stripped from the formatting tree, then any SVG attributes on that element that control layout and visual formatting are ignored when rendering the contents. However, SVG presentation attributes (https://www.w3.org/TR/SVG2/styling.html#TermPresentationAttribute) — which map to CSS properties— continue to affect value processing and inheritance [CSS-CASCADE-3] ;

## Spec Paragraph 2 (tag: `display-contents:19efc9`)

**Source**: SVG Elements (from `css-display-3.html`)
**Section ID**: `unbox-svg`
**Matched keywords**: display: contents, contents

> display: contents computes to display: none . The intention here is that the display: none behavior applies whenever the "rendering context" inside the element is different than the context outside of it. If the element’s child elements would not be valid children of the element’s parent, you cannot simply hoist them up the formatting tree. For example, text content and text formatting elements in SVG require a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) element context; if you remove a text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) , its child text content and elements are no longer valid. For that reason, display: contents on text (https://www.w3.org/TR/SVG2/text.html#elementdef-text) prevents the entire text element from being rendered. In contrast, any valid content inside a tspan (https://www.w3.org/TR/SVG2/text.html#elementdef-tspan) or textPath (https://www.w3.org/TR/SVG2/text.html#elementdef-textPath) is also valid content inside the parent text formatting context, so the hoisting behavior applies for these elements. Similarly, if hoisting would convert the children from non-rendered elements (https://www.w3.org/TR/SVG2/render.html#TermNonRenderedElement) (e.g., a shape inside a pattern (https://www.w3.org/TR/SVG2/pservers.html#elementdef-pattern) or symbol (https://www.w3.org/TR/SVG2/struct.html#elementdef-symbol) ) to rendered elements (https://www.w3.org/TR/SVG2/render.html#TermRenderedElement) (e.g., a shape that is a direct child of the svg (https://www.w3.org/TR/SVG2/struct.html#elementdef-svg) ), that is an invalid change of rendering context. Never-rendered container elements therefore cannot be "un-boxed" by display: contents . When an element is stripped from the formatting tree, then any SVG attributes on that element that control layout and visual formatting are ignored when rendering the contents. However, SVG presentation attributes (https://www.w3.org/TR/SVG2/styling.html#TermPresentationAttribute) — which map to CSS properties— continue to affect value processing and inheritance [CSS-CASCADE-3] ; thus such attributes can affect the layout and visual formatting of the element’s descendants by influencing the values of such properties on those descendants. MathML Elements For all MathML elements, display: contents computes to display: none . Appendix C: Box Construction Guidelines for Spec Authors This section is non-normative guidance for specification authors. A box cannot be blockified and inlinified at the same time; if such a thing would occur, define which wins over the other. Non-principal non-anonymous boxes can’t be blockified : blockification affects the element’s computed values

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

