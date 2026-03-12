# Spec Paragraph Review: Display Property — group 222/229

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

## Spec Paragraph 1 (tag: `display-property:8c1dce`)

**Source**: 7.2. Selecting Initial Letters (from `css-inline-3.html`)
**Section ID**: `selecting-drop-initials`
**Matched keywords**: inline-level

> ::first-letter, /* style first paragraph’s T */ img, /* style illuminated H */ span /* style phrase inside span */ { initial-letter: 2; } Note that since ::first-letter (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-letter) selects punctuation before or after the first letter, these characters are included in the initial letter when ::first-letter is used. The ::first-letter (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-letter) pseudo-element selects the quotation mark as well as the “M”. Should there be a way to opt out of this behavior? See GitHub Issue 310 . 7.3. Creating Initial Letters: the initial-letter property Name: initial-letter Value: (https://www.w3.org/TR/css-values/#value-defs) normal | (https://www.w3.org/TR/css-values-4/#comb-one) <number [1,∞] (https://www.w3.org/TR/css-values-4/#number-value) <integer [1,∞] (https://www.w3.org/TR/css-values-4/#integer-value) | <number [1,∞] && (https://www.w3.org/TR/css-values-4/#comb-all) [ drop | raise ] ? (https://www.w3.org/TR/css-values-4/#mult-opt) Initial: (https://www.w3.org/TR/css-cascade/#initial-values) normal Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) certain inline-level boxes and ::first-letter and inside ::marker boxes ( see prose (https://www.w3.org/TR/css-values-4/#integer-value) ) Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) the keyword normal (https://www.w3.org/TR/css-values-4/#number-value) or a number paired with an integer Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) by computed value type This property specifies the size and sink for dropped, raised, and sunken initial letters as the number of lines spanned. For example, the following code will create a 2-line dropped initial letter at the beginning of each paragraph that immediately follows a second-level heading: h2 + p::first-letter { initial-letter: 2; } It takes the following values: normal No special initial letter effect. Text behaves as normal.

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

