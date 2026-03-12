# Spec Paragraph Review: Display Property — group 111/229

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `display-property:b67500`)

**Source**: 7.3. Creating Initial Letters: the initial-letter property (from `css-inline-3.html`)
**Section ID**: `sizing-drop-initials`
**Matched keywords**: display, inline-level

> This first argument defines the size of the initial letter in terms of how many lines it occupies. Values less than one are invalid. <integer [1,∞] (https://www.w3.org/TR/css-values-4/#integer-value) This optional second argument defines the number of lines the initial letter should sink . A value of 1 indicates a raised initial (https://www.w3.org/TR/css-values-4/#integer-value) ; values greater than 1 indicate a sunken initial . Values less than one are invalid. raise Computes to an initial letter sink of 1 . drop Computes to an initial letter sink equal to the initial letter size floored to the nearest positive whole number. If the initial letter sink value is omitted, drop is assumed. Values other than normal cause the affected box to become an initial letter box , which is an in-flow (https://www.w3.org/TR/css-display-3/#in-flow) inline-level box (https://www.w3.org/TR/css-display-3/#inline-level-box) with special layout behavior. Here are some examples of initial-letter usage: initial-letter: 3 initial-letter: 3 3 initial-letter: 3 drop initial-letter: drop 3 Represents a dropped initial 3 lines high, 3 lines deep. initial-letter: 3 2 Represents a sunken initial 3 lines high, 2 lines deep. initial-letter: 3 1 initial-letter: 3 raise initial-letter: raise 3

## Spec Paragraph 2 (tag: `display-property:416f27`)

**Source**: 7.3. Creating Initial Letters: the initial-letter property (from `css-inline-3.html`)
**Section ID**: `sizing-drop-initials`
**Matched keywords**: display, inline-level

> Computes to an initial letter sink of 1 . drop Computes to an initial letter sink equal to the initial letter size floored to the nearest positive whole number. If the initial letter sink value is omitted, drop is assumed. Values other than normal cause the affected box to become an initial letter box , which is an in-flow (https://www.w3.org/TR/css-display-3/#in-flow) inline-level box (https://www.w3.org/TR/css-display-3/#inline-level-box) with special layout behavior. Here are some examples of initial-letter usage: initial-letter: 3 initial-letter: 3 3 initial-letter: 3 drop initial-letter: drop 3 Represents a dropped initial 3 lines high, 3 lines deep. initial-letter: 3 2 Represents a sunken initial 3 lines high, 2 lines deep. initial-letter: 3 1 initial-letter: 3 raise initial-letter: raise 3 Represents a raised initial 3 lines high, 1 line deep. initial-letter: 2.51 3 The size of the initial letter does not have to be an integral number of lines. In this case only the top aligns. In conjunction with other CSS properties, initial-letter can be used to create “adjacent initial letters,” where the initial letter is adjacent to the text: p::first-letter { initial-letter: 3; color: red; width: 5em; text-align: right; margin-left: -5em; } p { margin-left: 5em; } 7.3.1. Applicability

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

