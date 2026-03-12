# Spec Paragraph Review: Display Property — group 38/229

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

## Spec Paragraph 1 (tag: `display-property:fcb011`)

**Source**: 2.2. Embeddings and Overrides: the unicode-bidi property (from `css-writing-modes-4.html`)
**Section ID**: `unicode-bidi`
**Matched keywords**: inline-level, inline box, anonymous

> The box does not open an additional level of embedding with respect to the bidirectional algorithm. For inline boxes, implicit reordering works across box boundaries. embed If the box is inline, this value creates a directional embedding by opening an additional level of embedding with respect to the bidirectional algorithm. The direction of this embedding level is given by the direction property. Inside the box, reordering is done implicitly. This value has no effect on boxes that are not inline. isolate On an inline box, this bidi-isolates its contents. This is similar to a directional embedding (and increases the embedding level accordingly) except that each sequence of inline-level boxes uninterrupted by any block boundary or forced paragraph break is treated as an isolated sequence : the content within the sequence is ordered as if inside an independent paragraph with the base directionality specified by the box’s direction property. for the purpose of bidi resolution in its containing bidi paragraph, the sequence is treated as if it were a single Object Replacement Character (U+FFFC). In effect, neither is the content inside the box bidi-affected by the content surrounding the box, nor is the content surrounding the box bidi-affected by the content or specified directionality of the box. However, forced paragraph breaks within the box still create a corresponding break in the containing paragraph. This value has no effect on boxes that are not inline. bidi-override This value puts the box’s immediate inline content in a directional override . For an inline, this means that the box acts like a directional embedding in the bidirectional algorithm, except that reordering within it is strictly in sequence according to the direction property; the implicit part of the bidirectional algorithm is ignored. For a block container, the override is applied to an anonymous inline box that surrounds all of its content. isolate-override This combines the isolation behavior of isolate with the directional override behavior of bidi-override : to surrounding content, it is equivalent to isolate , but within the box content is ordered as if bidi-override were specified. It effectively nests a directional override inside an isolated sequence . plaintext

## Spec Paragraph 2 (tag: `display-property:89095f`)

**Source**: 2.2. Embeddings and Overrides: the unicode-bidi property (from `css-writing-modes-4.html`)
**Section ID**: `unicode-bidi`
**Matched keywords**: inline-level, inline box, anonymous

> On an inline box, this bidi-isolates its contents. This is similar to a directional embedding (and increases the embedding level accordingly) except that each sequence of inline-level boxes uninterrupted by any block boundary or forced paragraph break is treated as an isolated sequence : the content within the sequence is ordered as if inside an independent paragraph with the base directionality specified by the box’s direction property. for the purpose of bidi resolution in its containing bidi paragraph, the sequence is treated as if it were a single Object Replacement Character (U+FFFC). In effect, neither is the content inside the box bidi-affected by the content surrounding the box, nor is the content surrounding the box bidi-affected by the content or specified directionality of the box. However, forced paragraph breaks within the box still create a corresponding break in the containing paragraph. This value has no effect on boxes that are not inline. bidi-override This value puts the box’s immediate inline content in a directional override . For an inline, this means that the box acts like a directional embedding in the bidirectional algorithm, except that reordering within it is strictly in sequence according to the direction property; the implicit part of the bidirectional algorithm is ignored. For a block container, the override is applied to an anonymous inline box that surrounds all of its content. isolate-override This combines the isolation behavior of isolate with the directional override behavior of bidi-override : to surrounding content, it is equivalent to isolate , but within the box content is ordered as if bidi-override were specified. It effectively nests a directional override inside an isolated sequence . plaintext This value behaves as isolate except that for the purposes of the Unicode bidirectional algorithm, the base directionality of each of the box’s bidi paragraphs (if a block container) or isolated sequences (if an inline) is determined by following the heuristic in rules P2 and P3 of the Unicode bidirectional algorithm (rather than by using the direction property of the box). Following Unicode Bidirectional Algorithm clause HL3 [UAX9] , values other than normal effectively insert the corresponding Unicode bidi control codes

## Spec Paragraph 3 (tag: `display-property:d8e10d`)

**Source**: 4.2. Text Baselines (from `css-writing-modes-4.html`)
**Section ID**: `text-baselines`
**Matched keywords**: inline-level, block box, inline box

> The alphabetic baseline , which typically aligns with the bottom of uppercase Latin glyphs. central The central baseline , which typically crosses the center of the em box. If the font is missing this baseline, it is assumed to be halfway between the ascender ( over ) and descender ( under ) edges of the em box. In vertical typographic mode , the central baseline is used as the dominant baseline when text-orientation is mixed or upright . Otherwise the alphabetic baseline is used. A future CSS module will deal with baselines in more detail and allow the choice of other dominant baselines and alignment options. 4.3. Atomic Inline Baselines If an atomic inline (https://www.w3.org/TR/CSS2/visuren.html#inline-boxes) (such as an inline-block, inline-table, or replaced inline element) does not have a baseline, then the UA synthesizes a baseline table thus: alphabetic The alphabetic baseline is assumed to be at the under margin edge. central The central baseline is assumed to be halfway between the under and over margin edges of the box. The vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) property in [CSS2] defines the baseline of inline-table and inline-block boxes with some exceptions. 4.4. Baseline Alignment The dominant baseline (which can change based on the typographic mode ) is used in CSS for alignment in two cases: Aligning glyphs from different fonts within the same inline box. The glyphs are aligned by matching up the positions of the dominant baseline in their corresponding fonts. Aligning a child inline-level box within its parent. For the vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) value of baseline , child is aligned to the parent by matching the parent’s dominant baseline to the same baseline in the child. (E.g. if the parent’s dominant baseline is alphabetic, then the child’s alphabetic baseline is matched to the parent’s alphabetic baseline, even if the child’s dominant baseline is something else.) For values of sub , super , <length (https://www.w3.org/TR/css3-values/#length-value) , and <percentage (https://www.w3.org/TR/css3-values/#percentage-value) , the baselines are aligned as for baseline , but the child is shifted according to the offset given by its vertical-align value. (https://www.w3.org/TR/css3-values/#percentage-value)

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

