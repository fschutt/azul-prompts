# Spec Paragraph Review: Display Contents — group 1/41

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Display Contents** (id: `display-contents`): display: contents — element generates no box, children promoted

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2352 lines)

## Spec Paragraph 1 (tag: `display-contents:61992e`)

**Source**: 2.4. Layout-Internal Display Types: the table-* and ruby-* keywords (from `css-display-3.html`)
**Section ID**: `layout-specific-display`
**Matched keywords**: display: contents, contents, display-contents, no boxes, element itself

> table box └anonymous table-row-group box └table-row box └table-cell box This "fix-up" ensures that table layout has a predictable structure to operate on. 2.5. Box Generation: the none and contents keywords While display can control the types of boxes an element will generate, it can also control whether an element will generate any boxes at all. The <display-box keywords are defined as follows: " data-dfn-type="value" data-export id="valdef-display-contents" contents The element itself does not generate any boxes, but its children and pseudo-elements still generate boxes and text sequences as normal. For the purposes of box generation and layout, the element must be treated as if it had been replaced in the element tree by its contents (including both its source-document children and its pseudo-elements, such as ::before (https://www.w3.org/TR/css-pseudo-4/#selectordef-before) and ::after (https://www.w3.org/TR/css-pseudo-4/#selectordef-after) pseudo-elements, which are generated before/after the element’s children as normal). Note: As only the box tree is affected, any semantics based on the document tree, such as selector-matching, event handling, and property inheritance (https://www.w3.org/TR/css-cascade-5/#inheritance) , are not affected. As of writing, however, this is not implemented correctly in major browsers , so using this feature on the Web must be done with care as it can prevent accessibility tools from accessing the element’s semantics. This value computes to display: none on replaced elements and other elements whose rendering is not entirely controlled by CSS; see Appendix B: Effects of display: contents on Unusual Elements for details. Note: Replaced elements and form controls are treated specially because removing only the element’s own generating box is a more-or-less undefined operation. As this behavior may be refined if use cases (and more precise rendering models) develop, authors should use display: none rather than display: contents on such elements for forward-compatibility. " data-dfn-type="value" data-export id="valdef-display-none" none The element and its descendants generate no boxes or text sequences . Similarly, if a text node is defined to behave as display: none , it generates no text sequences . Elements with either of these values do not have inner or outer display types ,

## Spec Paragraph 2 (tag: `display-contents:af8feb`)

**Source**: 2.5. Box Generation: the none and contents keywords (from `css-display-3.html`)
**Section ID**: `box-generation`
**Matched keywords**: display: contents, contents, no boxes, element itself

> The element itself does not generate any boxes, but its children and pseudo-elements still generate boxes and text sequences as normal. For the purposes of box generation and layout, the element must be treated as if it had been replaced in the element tree by its contents (including both its source-document children and its pseudo-elements, such as ::before (https://www.w3.org/TR/css-pseudo-4/#selectordef-before) and ::after (https://www.w3.org/TR/css-pseudo-4/#selectordef-after) pseudo-elements, which are generated before/after the element’s children as normal). Note: As only the box tree is affected, any semantics based on the document tree, such as selector-matching, event handling, and property inheritance (https://www.w3.org/TR/css-cascade-5/#inheritance) , are not affected. As of writing, however, this is not implemented correctly in major browsers , so using this feature on the Web must be done with care as it can prevent accessibility tools from accessing the element’s semantics. This value computes to display: none on replaced elements and other elements whose rendering is not entirely controlled by CSS; see Appendix B: Effects of display: contents on Unusual Elements for details. Note: Replaced elements and form controls are treated specially because removing only the element’s own generating box is a more-or-less undefined operation. As this behavior may be refined if use cases (and more precise rendering models) develop, authors should use display: none rather than display: contents on such elements for forward-compatibility. " data-dfn-type="value" data-export id="valdef-display-none" none The element and its descendants generate no boxes or text sequences . Similarly, if a text node is defined to behave as display: none , it generates no text sequences . Elements with either of these values do not have inner or outer display types , because they don’t generate any boxes at all. Note: As these values cause affected elements to not generate a box, anonymous box generation rules will ignore the elided elements entirely, as if they did not exist in the box tree. Markup-based relationships, however, are not affected by these values, as they are solely rendering-time effects. For example, although they may affect which table cell appears in a column, they do not affect which table cell is associated with a particular column element . Similarly, they cannot affect which HTML summary element is associated with a particular table or whether a legend is considered to be labelling the contents of a particular fieldset .

## Spec Paragraph 3 (tag: `display-contents:353e71`)

**Source**: 2.4. Layout-Internal Display Types: the table-* and ruby-* keywords (from `css-display-3.html`)
**Section ID**: `layout-specific-display`
**Matched keywords**: contents, display-contents, element itself

> The element is an internal ruby element . It generates the appropriate internal ruby box which participates in a ruby formatting context (https://www.w3.org/TR/css-ruby-1/#ruby-formatting-context) . [CSS-RUBY-1] ruby-base and ruby-text have a flow inner display type . Boxes with layout-specific display types generate anonymous wrapper boxes around themselves when placed in an incompatible parent, as defined by their respective specifications. For example, Table Layout requires that a table-cell box must have a table-row parent box. If it is misparented, like so: < div style = "display:block;" < div style = "display:table-cell" ... </ div </ div It will generate wrapper boxes around itself, producing a structure like: block box └anonymous table box └anonymous table-row-group box └anonymous table-row box └table-cell box Even if the parent is another internal table element , if it’s not the correct one, wrapper boxes will be generated. For example, in the following markup: < div style = "display:table;" < div style = "display:table-row" < div style = "display:table-cell" ... </ div </ div </ div Anonymous wrapper box generation will produce: table box └anonymous table-row-group box └table-row box └table-cell box This "fix-up" ensures that table layout has a predictable structure to operate on. 2.5. Box Generation: the none and contents keywords While display can control the types of boxes an element will generate, it can also control whether an element will generate any boxes at all. The <display-box keywords are defined as follows: " data-dfn-type="value" data-export id="valdef-display-contents" contents The element itself does not generate any boxes, but its children and pseudo-elements still generate boxes and text sequences as normal. For the purposes of box generation and layout, the element must be treated as if it had been replaced in the element tree by its contents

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

