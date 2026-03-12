# Spec Paragraph Review: White Space Processing — group 4/17

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**White Space Processing** (id: `white-space-processing`): Collapsing, trimming, and segment break handling

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/text3/default.rs` (857 lines)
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

## Spec Paragraph 1 (tag: `white-space-processing:68af09`)

**Source**: 4.1.2. Phase II: Trimming and Positioning (from `css-text-3.html`)
**Section ID**: `white-space-phase-2`
**Matched keywords**: white-space, collapsible, segment break, preserved

> < p 0 0 0 0 </ p The sample above would be rendered as follows: 0 0 0 0 If p { text-align : right ; } was added, the result would be as follows: 0 0 0 0 As the preserved spaces at the end of lines without a forced break must hang , they are not considered when placing the rest of the line during text alignment. When aligning towards the end, this means any such spaces will overflow, and will not prevent the rest of the line’s content from being flush with the edge of the line. On the other hand, preserved spaces at the end of a line with a forced break conditionally hang . Since the space at the end of the last line would not overflow in this example, it does not hang and therefore is considered during text alignment. In the following example, there is not enough room on any line to fit the end-of-line spaces, so they hang on all lines: the one on the line without a forced break because it must, as well as the one on the line with a forced break, because it conditionally hangs and overflows. An underline is added to help visualize the spaces. p { white-space : pre-wrap ; width : 3 ch ; border : solid 1 px ; font-family : monospace ; } < p 0 0 0 0 </ p 0 0 0 0 The last line is not wrapped before the last 0 because characters that conditionally hang are not considered when measuring the line’s contents for fit. 4.1.3. Segment Break Transformation Rules When white-space is pre , pre-wrap , break-spaces , or pre-line , segment breaks are not collapsible and are instead transformed into a preserved line feed (U+000A). For other values of white-space , segment breaks are collapsible ,

## Spec Paragraph 2 (tag: `white-space-processing:7e9529`)

**Source**: 4.1.2. Phase II: Trimming and Positioning (from `css-text-3.html`)
**Section ID**: `white-space-phase-2`
**Matched keywords**: white-space, collapsible, segment break, preserved

> p { white-space : pre-wrap ; width : 3 ch ; border : solid 1 px ; font-family : monospace ; } < p 0 0 0 0 </ p 0 0 0 0 The last line is not wrapped before the last 0 because characters that conditionally hang are not considered when measuring the line’s contents for fit. 4.1.3. Segment Break Transformation Rules When white-space is pre , pre-wrap , break-spaces , or pre-line , segment breaks are not collapsible and are instead transformed into a preserved line feed (U+000A). For other values of white-space , segment breaks are collapsible , and are collapsed as follows: First, any collapsible segment break immediately following another collapsible segment break is removed. Then any remaining segment break is either transformed into a space (U+0020) or removed depending on the context before and after the break. The rules for this operation are UA-defined in this level. Note: The white space processing rules have already removed any tabs and spaces around the segment break before this context is evaluated. The purpose of the segment break transformation rules (and white space collapsing in general) is to “unbreak” text that has been broken into segments to make the document source code easier to work with. In languages that use word separators, such as English and Korean, “unbreaking” a line requires joining the two lines with a space . Here is an English paragraph that is broken into multiple lines in the source code so that it can be more easily read and edited in a text editor. Here is an English paragraph that is broken into multiple lines in the source code so that it can be more easily read and edited in a text editor. Eliminating a line break in English requires maintaining a space in its place. In languages that have no word separators, such as Chinese, “unbreaking” a line requires joining the two lines with no intervening space. 這個段落是那麼長， 在一行寫不行。最好 用三行寫。 這個段落是那麼長，在一行寫不行。最好用三行寫。 Eliminating a line break in Chinese

## Spec Paragraph 3 (tag: `white-space-processing:bd11da`)

**Source**: 3. White Space and Wrapping: the white-space property (from `css-text-3.html`)
**Section ID**: `white-space-property`
**Matched keywords**: white-space, segment break, preserved

> Like normal , this value collapses consecutive white space characters and allows wrapping, but it preserves segment breaks in the source as forced line breaks . White space that was not removed or collapsed due to white space processing is called preserved white space . Note: In some cases, preserved white space and other space separators can hang when at the end of the line; this can affect whether they are measured for intrinsic sizing (https://www.w3.org/TR/css-sizing-3/#intrinsic-sizing) . The following informative table summarizes the behavior of various white-space values: New Lines Spaces and Tabs Text Wrapping End-of-line spaces End-of-line other space separators normal Collapse Collapse Wrap Remove Hang pre Preserve Preserve No wrap Preserve No wrap nowrap Collapse Collapse No wrap Remove Hang pre-wrap Preserve Preserve Wrap Hang Hang break-spaces Preserve Preserve Wrap Wrap Wrap pre-line Preserve Collapse Wrap Remove Hang See White Space Processing Rules for details on how white space collapses. See Line Breaking for details on wrapping behavior. 4. White Space Processing & Control Characters The source text of a document often contains formatting that is not relevant to the final rendering: for example, breaking the source into segments (lines) for ease of editing or adding white space characters such as tabs and spaces to indent the source code. CSS white space processing allows the author to control interpretation of such formatting: to preserve or collapse it away when rendering the document. White space processing in CSS (which is controlled with the white-space property)

**Full spec**: https://www.w3.org/TR/css-text-3/#white-space-processing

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

