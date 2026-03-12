# Spec Paragraph Review: Display Property — group 3/229

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Display Property** (id: `display-property`): Box generation and display types

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2352 lines)
- `css/src/props/layout/display.rs` (363 lines)
- `core/src/dom.rs` (4615 lines)

## Relevant Types

- `css/src/props/layout/display.rs:11` — enum LayoutDisplay
- `css/src/props/layout/display.rs:117` — enum LayoutFloat
- `core/src/dom.rs:63` — enum InputType
- `core/src/dom.rs:145` — struct TagId
- `core/src/dom.rs:186` — struct ScrollTagId
- `core/src/dom.rs:217` — enum ScrollbarOrientation
- `core/src/dom.rs:226` — struct DomNodeHash
- `core/src/dom.rs:240` — enum NodeType
- `core/src/dom.rs:791` — enum FormattingContext
- `core/src/dom.rs:867` — enum On
- `core/src/dom.rs:952` — struct VirtualViewNode
- `core/src/dom.rs:962` — enum IdOrClass
- `core/src/dom.rs:1001` — struct AttributeNameValue
- `core/src/dom.rs:1013` — enum AttributeType
- `core/src/dom.rs:1262` — struct NodeData
- `core/src/dom.rs:1342` — struct ComponentOrigin
- `core/src/dom.rs:1394` — struct NodeDataExt
- `core/src/dom.rs:1445` — struct DatasetMergeCallback
- `core/src/dom.rs:1538` — enum TabIndex
- `core/src/dom.rs:1593` — struct NodeFlags
- `core/src/dom.rs:2619` — struct DomId
- `core/src/dom.rs:2654` — struct DomNodeId
- `core/src/dom.rs:2678` — struct Dom

## Spec Paragraph 1 (tag: `display-property:ee2d65`)

**Source**: 2.6. Precomposed Inline-level Display Values (from `css-display-3.html`)
**Section ID**: `legacy-display`
**Matched keywords**: display, block-level, inline-level, block box, inline box, anonymous

> Computes to inline grid . Note: Although these keywords and their equivalents compute to the same value, their specified values (https://www.w3.org/TR/css-cascade-5/#specified-value) remain distinct. Note: The getComputedStyle() (https://www.w3.org/TR/cssom-1/#dom-window-getcomputedstyle) serialization rules will always output these precomposed keywords rather than the equivalent two-keyword pairs due to the shortest, most backwards-compatible serialization principle (https://www.w3.org/TR/cssom-1/#serializing-css-values) . 2.7. Automatic Box Type Transformations Some layout effects require blockification or inlinification of the box type, which sets the box’s computed (https://www.w3.org/TR/css-cascade-5/#computed-value) outer display type to block or inline (respectively). (This has no effect on display types that generate no box at all, such as none or contents .) Additionally: If a block box ( block flow ) is inlinified , its inner display type is set to flow-root so that it remains a block container. If an inline box ( inline flow ) is inlinified , it recursively inlinifies all of its in-flow children, so that no block-level descendants break up the inline formatting context in which it participates. For legacy reasons, if an inline block box ( inline flow-root ) is blockified , it becomes a block box (losing its flow-root nature). For consistency, a run-in flow-root box also blockifies to a block box. If a layout-internal box is blockified , its inner display type converts to flow so that it becomes a block container . Inlinification has no effect on layout-internal boxes. (However, placement in such an inline context will typically cause them to be wrapped in an appropriately-typed anonymous inline-level box.) Note: There are two methods used to fix up box types when a box is mismatched to its context.

## Spec Paragraph 2 (tag: `display-property:29e38c`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: display, block-level, inline-level, block box, inline box, anonymous

> Content that participates in block layout . Specifically, block-level boxes. inline box A non-replaced inline-level box whose inner display type is flow . The contents of an inline box participate in the same inline formatting context as the inline box itself. inline Used as a shorthand for inline box or inline-level box where unambiguous, or as an adjective meaning inline-level . The latter usage is deprecated. atomic inline An inline-level box that is replaced (such as an image) or that establishes a new formatting context (such as an inline-block or inline-table ) and cannot split across lines (as inline boxes and ruby containers (https://www.w3.org/TR/css-ruby-1/#ruby-container) can). Any inline-level box whose inner display type is not flow establishes a new formatting context of the specified inner display type . block container A block container either contains only inline-level boxes participating in an inline formatting context , or contains only block-level boxes participating in a block formatting context (possibly generating anonymous block boxes to ensure this constraint, as defined in CSS2§9.2.1.1 (https://www.w3.org/TR/CSS2/visuren.html#anonymous-block-level) ). A block container that contains only inline-level content establishes a new inline formatting context . The element then also generates a root inline box (https://www.w3.org/TR/css-inline-3/#root-inline-box) which wraps all of its inline content. Note, this root inline box (https://www.w3.org/TR/css-inline-3/#root-inline-box) concept effectively replaces the "anonymous inline element" concept introduced in CSS2§9.2.2.1 (https://www.w3.org/TR/CSS2/visuren.html#anonymous) . A block container establishes a new block formatting context if its parent formatting context is not a block formatting context ; otherwise, when participating in a block formatting context itself, it either establishes a new block formatting context for its contents or continues the one in which it participates, as determined by the constraints of other properties (such as overflow or align-content (https://www.w3.org/TR/css-align-3/#propdef-align-content) ).

## Spec Paragraph 3 (tag: `display-property:3e77ac`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: display, block-level, inline-level, block box, inline box, anonymous

> An inline-level box that is replaced (such as an image) or that establishes a new formatting context (such as an inline-block or inline-table ) and cannot split across lines (as inline boxes and ruby containers (https://www.w3.org/TR/css-ruby-1/#ruby-container) can). Any inline-level box whose inner display type is not flow establishes a new formatting context of the specified inner display type . block container A block container either contains only inline-level boxes participating in an inline formatting context , or contains only block-level boxes participating in a block formatting context (possibly generating anonymous block boxes to ensure this constraint, as defined in CSS2§9.2.1.1 (https://www.w3.org/TR/CSS2/visuren.html#anonymous-block-level) ). A block container that contains only inline-level content establishes a new inline formatting context . The element then also generates a root inline box (https://www.w3.org/TR/css-inline-3/#root-inline-box) which wraps all of its inline content. Note, this root inline box (https://www.w3.org/TR/css-inline-3/#root-inline-box) concept effectively replaces the "anonymous inline element" concept introduced in CSS2§9.2.2.1 (https://www.w3.org/TR/CSS2/visuren.html#anonymous) . A block container establishes a new block formatting context if its parent formatting context is not a block formatting context ; otherwise, when participating in a block formatting context itself, it either establishes a new block formatting context for its contents or continues the one in which it participates, as determined by the constraints of other properties (such as overflow or align-content (https://www.w3.org/TR/css-align-3/#propdef-align-content) ). Note: A block container box can both establish a block formatting context and an inline formatting context simultaneously. block box A block-level box that is also a block container . Note: Not all block container boxes are block-level boxes: non-replaced inline blocks and non-replaced table cells, for example, are block containers but not block-level boxes. Similarly, not all block-level boxes are block containers: block-level replaced elements ( display: block ) and flex containers ( display: flex ), for example, are not block containers. block

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#display-prop, https://www.w3.org/TR/css-display-3/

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

