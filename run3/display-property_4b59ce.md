# Spec Paragraph Review: Display Property — group 37/229

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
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

## Spec Paragraph 1 (tag: `display-property:4b59ce`)

**Source**: 7.3. Creating Initial Letters: the initial-letter property (from `css-inline-3.html`)
**Section ID**: `sizing-drop-initials`
**Matched keywords**: display, inline-level, inline box

> p::first-letter { initial-letter: 3; color: red; width: 5em; text-align: right; margin-left: -5em; } p { margin-left: 5em; } 7.3.1. Applicability To give authors more control over which characters can be styled as an initial letter and to allow the possibility of multi-character initial letters (such as for first word or first phrase styling), the initial-letter property applies not just to the CSS-defined ::first-letter (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-letter) pseudo-element, but also to inside (https://www.w3.org/TR/css-lists-3/#valdef-list-style-position-inside) -positioned ::marker (https://www.w3.org/TR/css-pseudo-4/#selectordef-marker) pseudo-elements and to inline-level boxes (https://www.w3.org/TR/css-display-3/#inline-level-box) that are placed at the start of the first line. Specifically, initial-letter applies to any inline-level box —​including any such ::first-letter or ::marker box—​that is the first child of its parent box and whose ancestors (if any) that are descendants of its containing block (https://www.w3.org/TR/css-display-3/#containing-block) are all first-child inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) that have a computed (https://www.w3.org/TR/CSS21/cascade.html#computed-value) initial-letter value of normal . For example, the <span , <em , and <b elements in the following example are "first-most inline-level descendants" of the <p , but the <strong element is not: <p <span <em <b This</b phrase</em is styled <strong specially</strong .</span … If we apply the following rules: em { initial-letter: 2; } b, strong { initial-letter: 3; } The initial-letter property will take effect only on the <em . The styling on <b is ignored, as it has an ancestor already styled as an initial letter ; and the styling on <strong is ignored because it is a second sibling. The result might be rendered as If initial-letter is applied to an inline-level box (https://www.w3.org/TR/css-display-3/#inline-level-box) that is not positioned at the start of the line due to bidi reordering or which is otherwise preceded by other inline-level (https://www.w3.org/TR/css-display-3/#inline-level) content, its used value (https://www.w3.org/TR/CSS21/cascade.html#used-value) is normal ,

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

