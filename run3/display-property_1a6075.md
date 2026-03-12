# Spec Paragraph Review: Display Property — group 131/229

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

## Spec Paragraph 1 (tag: `display-property:1a6075`)

**Source**: 2.3. Example of Bidirectional Text (from `css-writing-modes-4.html`)
**Section ID**: `bidi-example`
**Matched keywords**: display, inline-level

> <section dir=rtl <para HEBREW1 HEBREW2 english3 HEBREW4 HEBREW5</para <para HEBREW6 <emphasis HEBREW7</emphasis HEBREW8</para </section <section dir=ltr <para english9 english10 english11 HEBREW12 HEBREW13</para <para english14 english15 english16</para <para english17 <quote dir=rtl HEBREW18 english19 HEBREW20</quote </para </section Since this is arbitrary XML, the style sheet is responsible for setting the writing direction. This is the style sheet: /* Rules for bidi */ [dir=rtl] {direction: rtl; unicode-bidi: isolate; } [dir=ltr] {direction: ltr; unicode-bidi: isolate; } /* Rules for presentation */ section, para {display: block;} emphasis {font-weight: bold;} quote {font-style: italic;} If the line length is long, the formatting of this text might look like this: 5WERBEH 4WERBEH english3 2WERBEH 1WERBEH 8WERBEH 7WERBEH 6WERBEH english9 english10 english11 13WERBEH 12WERBEH english14 english15 english16 english17 20WERBEH english19 18WERBEH The first <section element is a block with a right-to-left base direction, the second <section element is a block with a left-to-right base direction. The <para s are blocks that inherit the base direction from their parents. Thus, the first two <para s are read starting at the top right, the final three are read starting at the top left. The <emphasis element is inline-level, and since its value for unicode-bidi is normal (the initial value), it has no effect on the ordering of the text. The <quote element, on the other hand, creates an isolated sequence with the given internal directionality. Note that this causes HEBREW18 to be to the right of english19 . If lines have to be broken, the same text might format like this: 2WERBEH 1WERBEH -EH 4WERBEH english3 5WERB -EH 7WERBEH 6WERBEH 8WERB english9 english10 en- glish11 12WERBEH 13WERBEH english14 english15 english16 english17 18WERBEH 20WERBEH english19 Notice that because HEBREW18 must be read before english19 , it is on the line above english19 . Just breaking the long line from the earlier formatting would not have worked. Note also that the first syllable from english19 might have fit on the previous line, but hyphenation of left-to-right words in a right-to-left context, and vice versa, is usually suppressed to avoid having to display a hyphen in the middle of a line. 2.4. Applying the Bidirectional Reordering Algorithm User agents that support bidirectional text must apply the Unicode bidirectional algorithm to every sequence of inline-level boxes uninterrupted by any block boundary or “ bidi type B ” forced paragraph break . This sequence forms the paragraph unit in the bidirectional algorithm. 2.4.1. Bidi Paragraph Embedding Levels In CSS, the paragraph embedding level must be set (following UAX9 clause HL1 ) according to the direction property of the paragraph’s containing block rather than by the heuristic given in steps P2 and P3 of the Unicode algorithm. There is, however, one exception: when the computed unicode-bidi of the paragraph’s containing block is plaintext ,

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

