# Spec Paragraph Review: Text Alignment & Spacing — group 1/29

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Text Alignment & Spacing** (id: `text-alignment-spacing`): text-align, letter-spacing, word-spacing in inline layout

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/solver3/fc.rs` (7668 lines)
- `css/src/props/style/text.rs` (2952 lines)

## Relevant Types

- `css/src/props/style/text.rs:28` — struct StyleTextColor
- `css/src/props/style/text.rs:57` — enum StyleTextAlign
- `css/src/props/style/text.rs:91` — struct StyleLetterSpacing
- `css/src/props/style/text.rs:124` — struct StyleWordSpacing
- `css/src/props/style/text.rs:157` — struct StyleLineHeight
- `css/src/props/style/text.rs:179` — struct StyleTabSize
- `css/src/props/style/text.rs:214` — enum StyleWhiteSpace
- `css/src/props/style/text.rs:256` — enum StyleHyphens
- `css/src/props/style/text.rs:294` — enum StyleLineBreak
- `css/src/props/style/text.rs:337` — enum StyleWordBreak
- `css/src/props/style/text.rs:373` — enum StyleOverflowWrap
- `css/src/props/style/text.rs:411` — enum StyleTextAlignLast
- `css/src/props/style/text.rs:456` — enum StyleDirection
- `css/src/props/style/text.rs:485` — enum StyleUserSelect
- `css/src/props/style/text.rs:521` — enum StyleTextDecoration
- `css/src/props/style/text.rs:557` — enum StyleVerticalAlign
- `css/src/props/style/text.rs:794` — struct StyleTextIndent
- `css/src/props/style/text.rs:962` — struct StyleInitialLetter
- `css/src/props/style/text.rs:1093` — struct StyleLineClamp
- `css/src/props/style/text.rs:1184` — struct StyleHangingPunctuation
- `css/src/props/style/text.rs:1277` — enum StyleTextCombineUpright
- `css/src/props/style/text.rs:2097` — struct CaretColor
- `css/src/props/style/text.rs:2133` — struct CaretAnimationDuration
- `css/src/props/style/text.rs:2175` — struct CaretWidth
- `css/src/props/style/text.rs:2339` — enum StyleUnicodeBidi
- `css/src/props/style/text.rs:2429` — enum StyleTextBoxTrim
- `css/src/props/style/text.rs:2514` — enum StyleTextBoxEdge
- `css/src/props/style/text.rs:2598` — enum StyleDominantBaseline
- `css/src/props/style/text.rs:2697` — enum StyleAlignmentBaseline
- `css/src/props/style/text.rs:2793` — enum StyleInitialLetterAlign
- `css/src/props/style/text.rs:2877` — enum StyleInitialLetterWrap

## Spec Paragraph 1 (tag: `text-alignment-spacing:d9ea45`)

**Source**: Informative References (from `css-text-3.html`)
**Section ID**: `informative`
**Matched keywords**: text-align, text-align-all, text-align-last, letter-spacing, text-justify, justify, inter-word, inter-character

> General Rules for Punctuation (《标点符号用法》). 2011. GB/T 15834―2011. In Chinese. Property Index Name Value Initial Applies to Inh. %ages Anim­ation type Canonical order Com­puted value hanging-punctuation none | [ first || [ force-end | allow-end ] || last ] none text yes n/a discrete per grammar specified keyword(s) hyphens none | manual | auto manual text yes n/a discrete n/a specified keyword letter-spacing normal | <length normal inline boxes and text yes n/a by computed value type n/a an absolute length line-break auto | loose | normal | strict | anywhere auto text yes n/a discrete n/a specified keyword overflow-wrap normal | break-word | anywhere normal text yes n/a discrete n/a specified keyword tab-size <number [0,∞] | <length [0,∞] 8 text yes n/a by computed value type n/a the specified number or absolute length text-align start | end | left | right | center | justify | match-parent | justify-all start block containers yes see individual properties discrete n/a see individual properties text-align-all start | end | left | right | center | justify | match-parent start block containers yes n/a discrete n/a keyword as specified, except for match-parent which computes as defined above text-align-last auto | start | end | left | right | center | justify | match-parent auto block containers yes n/a discrete n/a keyword as specified, except for match-parent which computes as defined above text-indent [ <length-percentage ] && hanging? && each-line? 0 block containers yes refers to block container’s own inline-axis inner size by computed value type per grammar computed <length-percentage value, plus any specified keywords text-justify auto | none | inter-word | inter-character auto text yes n/a discrete n/a specified keyword (except for the distribute legacy value) text-transform none | [capitalize | uppercase | lowercase ] || full-width || full-size-kana

## Spec Paragraph 2 (tag: `text-alignment-spacing:0ea31d`)

**Source**: 6.4. Justification Method: the text-justify property (from `css-text-3.html`)
**Section ID**: `text-justify-property`
**Matched keywords**: letter-spacing, word-spacing, text-justify, justify, inter-word, inter-character

> Justification adjusts spacing at word separators only (effectively varying the used word-spacing on the line). This behavior is typical for languages that separate words using spaces, like English or Korean. Mixed-script text with text-justify: inter-word inter-character Justification adjusts spacing between each pair of adjacent typographic character units (effectively varying the used letter-spacing on the line). This value is sometimes used in East Asian systems such as Japanese. Mixed-script text with text-justify: inter-character For legacy reasons, UAs must also support the alternate keyword distribute which must compute to inter-character , thus having the exact same meaning and behavior. UAs may treat this as a legacy value alias (https://www.w3.org/TR/css-cascade-5/#css-legacy-value-alias) . Since optimal justification is language -sensitive, authors should correctly language-tag their content for the best results. Note: The guidelines in this level of CSS do not describe a complete justification algorithm. They are merely a minimum set of requirements that a complete algorithm should meet. Limiting the set of requirements gives UAs some latitude in choosing a justification algorithm that meets their needs and desired balance of quality, speed, and complexity. 6.4.1. Expanding and Compressing Text When justifying text, the user agent takes the remaining space between the ends of a line’s contents and the edges of its line box, and distributes that space throughout its content so that the contents exactly fill the line box. The user agent may alternatively distribute negative space, putting more content on the line than would otherwise fit under normal spacing conditions. A justification opportunity is a point where the justification algorithm may alter spacing within the text. A justification opportunity can be provided by a single typographic character unit (such as a word separator ), or by the juxtaposition of two typographic character units . As with controls for soft wrap opportunities , whether a typographic character unit provides a justification opportunity is controlled by the text-justify value of its parent;

## Spec Paragraph 3 (tag: `text-alignment-spacing:600fda`)

**Source**: 6.1. Text Alignment: the text-align shorthand (from `css-text-3.html`)
**Section ID**: `text-align-property`
**Matched keywords**: text-align, text-align-all, text-align-last, text-justify, justify

> Inline-level content is aligned to the line-left (https://www.w3.org/TR/css-writing-modes-4/#line-left) edge of the line box. (In vertical writing modes, this can be either the physical top or bottom, depending on writing-mode (https://www.w3.org/TR/css-writing-modes-4/#propdef-writing-mode) .) [CSS-WRITING-MODES-4] right Inline-level content is aligned to the line-right (https://www.w3.org/TR/css-writing-modes-4/#line-right) edge of the line box. (In vertical writing modes, this can be either the physical top or bottom, depending on writing-mode (https://www.w3.org/TR/css-writing-modes-4/#propdef-writing-mode) .) [CSS-WRITING-MODES-4] center Inline-level content is centered within the line box. justify Text is justified according to the method specified by the text-justify property, in order to exactly fill the line box. Unless otherwise specified by text-align-last , the last line before a forced break or the end of the block is start -aligned. justify-all Sets both text-align-all and text-align-last to justify , forcing the last line to justify as well. match-parent This value behaves the same as inherit (https://www.w3.org/TR/css-cascade-5/#valdef-all-inherit) (computes to its parent’s computed value) except that an inherited value (https://www.w3.org/TR/css-cascade-5/#inherited-value) of start or end is interpreted against the parent’s direction (https://www.w3.org/TR/css-writing-modes-3/#propdef-direction) value and results in a computed value of either left or right . Computes to start when specified on the root element (https://www.w3.org/TR/css-display-3/#root-element) . When specified on the text-align shorthand, sets both text-align-all and text-align-last to match-parent .

**Full spec**: https://www.w3.org/TR/css-text-3/#text-align-property, https://www.w3.org/TR/css-text-3/#letter-spacing-property, https://www.w3.org/TR/css-text-3/#word-spacing-property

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

