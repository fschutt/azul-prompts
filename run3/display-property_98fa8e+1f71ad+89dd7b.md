# Spec Paragraph Review: Display Property — group 31/229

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

## Spec Paragraph 1 (tag: `display-property:98fa8e`)

**Source**: 4.2.2. Alignment Baseline Type: the alignment-baseline longhand (from `css-inline-3.html`)
**Section ID**: `alignment-baseline-property`
**Matched keywords**: display, inline-level, inline box

> Use the dominant baseline choice of the parent. text-bottom Use the text-under baseline . alphabetic Use the alphabetic baseline . ideographic Use the ideographic-under baseline . middle In general, use the x-middle baselines ; except under text-orientation: upright (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) (where the alphabetic and x-height baselines are essentially meaningless) use the central baseline instead. central Use the central baseline . mathematical Use the math baseline . text-top Use the text-over baseline . When performing baseline alignment (https://www.w3.org/TR/css-align-3/#baseline-alignment) , these values specify which baseline of the box is aligned to the corresponding baseline of its alignment context (https://www.w3.org/TR/css-align-3/#shared-alignment-context) . (In an inline formatting context , inline-level (https://www.w3.org/TR/css-display-3/#inline-level) box fragments (https://www.w3.org/TR/css-break-4/#box-fragment) and glyphs share an alignment context established by their parent inline box (https://www.w3.org/TR/css-display-3/#inline-box) fragment along its inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . For other formatting contexts (https://www.w3.org/TR/css-display-3/#formatting-context) , see CSS Box Alignment 3 § 9.2 Baseline Alignment Grouping (https://www.w3.org/TR/css-align-3/#baseline-terms) .) In SVG text layout, these values instead specify the baseline that is aligned to the SVG current text position . 4.2.2.1. Legacy Values for SVG

## Spec Paragraph 2 (tag: `display-property:1f71ad`)

**Source**: 4.2.2. Alignment Baseline Type: the alignment-baseline longhand (from `css-inline-3.html`)
**Section ID**: `alignment-baseline-property`
**Matched keywords**: display, inline-level, inline box

> Use the central baseline . mathematical Use the math baseline . text-top Use the text-over baseline . When performing baseline alignment (https://www.w3.org/TR/css-align-3/#baseline-alignment) , these values specify which baseline of the box is aligned to the corresponding baseline of its alignment context (https://www.w3.org/TR/css-align-3/#shared-alignment-context) . (In an inline formatting context , inline-level (https://www.w3.org/TR/css-display-3/#inline-level) box fragments (https://www.w3.org/TR/css-break-4/#box-fragment) and glyphs share an alignment context established by their parent inline box (https://www.w3.org/TR/css-display-3/#inline-box) fragment along its inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . For other formatting contexts (https://www.w3.org/TR/css-display-3/#formatting-context) , see CSS Box Alignment 3 § 9.2 Baseline Alignment Grouping (https://www.w3.org/TR/css-align-3/#baseline-terms) .) In SVG text layout, these values instead specify the baseline that is aligned to the SVG current text position . 4.2.2.1. Legacy Values for SVG SVG implementations may support the following aliases in order to support legacy content: text-before-edge aliasing text-top text-after-edge aliasing text-bottom These values are not allowed in the vertical-align shorthand. 4.2.3. Post-Alignment Shift: the baseline-shift longhand Name: baseline-shift Value: (https://www.w3.org/TR/css-values/#value-defs) <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | (https://www.w3.org/TR/css-values-4/#comb-one) sub | super | top | center | bottom

## Spec Paragraph 3 (tag: `display-property:89dd7b`)

**Source**: 4.2.3. Post-Alignment Shift: the baseline-shift longhand (from `css-inline-3.html`)
**Section ID**: `baseline-shift-property`
**Matched keywords**: display, inline-level, inline box

> Align the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of the aligned subtree with the line-under edge of the line box . The aligned subtree of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) contains the layout bounds of that box and the aligned subtrees of all child inline boxes whose computed alignment-baseline value is not itself a line-relative shift value . The line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree is the highest over (https://www.w3.org/TR/css-writing-modes-4/#over) edge of the layout bounds in the subtree, and the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge is analogously the lowest. The line-relative shift values don’t fit perfectly in the dichotomy between alignment-baseline and baseline-shift . There’s decent arguments for either option. They’re currently drafted here, but if there’s a strong argument to move them, please file an issue for consideration. 4.2.3.1. Legacy Values for SVG User agents may additionally support the keyword baseline as computing to 0 if is necessary for them to support legacy SVG content. This value is not allowed in the vertical-align shorthand. We would prefer to remove the baseline value, and are looking for feedback from SVG user agents as to whether it’s necessary. 5. Logical Heights and Inter-line Spacing The block-axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) sizing of a line box depends on the sizes and alignment of its inline-level (https://www.w3.org/TR/css-display-3/#inline-level) contents. This sizing is controlled by the line-height and line-fit-edge properties. 5.1. Line Spacing: the line-height property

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

