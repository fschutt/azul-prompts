# Spec Paragraph Review: Text Alignment & Spacing — group 7/29

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `text-alignment-spacing:71314a`)

**Source**: Appendix C: (from `css-text-3.html`)
**Section ID**: `default-stylesheet`
**Matched keywords**: text-align, letter-spacing, inter-character

> /* make option elements align together */ option { text-align : match-parent ; } Appendix D: Scripts and Spacing This appendix is normative. Typographic behavior varies somewhat by language, but varies drastically by writing system. This appendix categorizes some common scripts in Unicode 6.0 according to their justification and spacing behavior. Category descriptions are descriptive, not prescriptive; the determining factor is the prioritization of justification opportunities . block scripts CJK and by extension all Wide characters (see East Asian Width [UAX11] ). The following Unicode scripts are included: Bopomofo, Han, Hangul, Hiragana, Katakana, and Yi. Characters of the East Asian Width property Wide and Fullwidth are also included, but Ambiguous characters are included only if the writing system is Chinese , Korean , or Japanese . clustered scripts Clustered scripts have discrete units and break only at word boundaries, but do not use visible word separators. They prioritize stretching spaces, but comfortably admit inter-character spacing for justification. The clustered scripts include, but are not limited to, the following Unicode scripts : Khmer, Lao, Myanmar, New Tai Lue, Tai Le, Tai Tham, Tai Viet, Thai cursive scripts Cursive scripts do not admit gaps between their letters for either justification or letter-spacing . The following Unicode scripts are included: Arabic, Hanifi Rohingya, Mandaic, Mongolian, N’Ko, Phags Pa, Syriac Note: Indic scripts with baseline connectors (such as Devanagari and Gujarati) are not considered cursive scripts , and do admit such gaps between typographic character units . See Indic Layout Requirements (https://www.w3.org/TR/ilreq/) . [ILREQ] User agents should update this list as they update their Unicode support to handle as-yet-unencoded cursive scripts in future versions of Unicode, and are encouraged to ask the CSSWG to update this spec accordingly. Appendix E: Characters and Properties This appendix is normative. Unicode defines four code point-level properties that are referenced in CSS typesetting: East Asian width property Defined in Unicode Standard Annex #11 [UAX11] and given as the East_Asian_Width property

## Spec Paragraph 2 (tag: `text-alignment-spacing:c8a926`)

**Source**: 8.3. Bidirectionality and Line Boxes (from `css-text-3.html`)
**Section ID**: `bidi-linebox`
**Matched keywords**: text-align, letter-spacing, word-spacing

> < block style = "unicode-bidi: plaintext" français فارسی français فارسی français فارسی </ block Because neutral characters (such as punctuation) and isolated runs are skipped when finding the inline base direction of a plaintext bidi paragraph , the line box in the following example will be left-to-right (and thus left-aligned given text-align: start ), as dictated by the first strong character, ‘h’: < para style = "display: block; direction: rtl; unicode-bidi:plaintext" “ < quote style = "unicode-bidi:plaintext" שלום! </ quote ”, they said. </ para < textarea style = "direction: rtl; unicode-bidi:plaintext" Hello! </ textarea Because of unicode-bidi: plaintext (https://www.w3.org/TR/css-writing-modes-3/#propdef-unicode-bidi) , the “Hello!” is typeset LTR (i.e. with the exclamation mark on the right side) and left-aligned, ignoring the containing block’s RTL direction (https://www.w3.org/TR/css-writing-modes-3/#propdef-direction) . This makes the empty line following it LTR as well, which means that a caret on that line should appear at its left edge. The empty first line, however, is right-aligned: having no preceding line, it assumes the RTL direction of its containing block. Appendix A: Text Processing Order of Operations This appendix is normative. The following list defines the order of text operations. (Implementations are not bound to this order as long as the resulting layout is the same.) white space processing part I (pre-wrapping) text transformation text combination (https://www.w3.org/TR/css-writing-modes-4/#text-combine-upright) [CSS-WRITING-MODES-4] text orientation (https://www.w3.org/TR/css-writing-modes-4/#text-orientation) [CSS-WRITING-MODES-4] text wrapping while applying per line: indentation bidirectional reordering (https://www.w3.org/TR/css-writing-modes-4/#text-direction) [CSS2] / [CSS-WRITING-MODES-4] white space processing part II font/glyph selection and positioning (https://www.w3.org/TR/css-fonts-3/) [CSS-FONTS-3] letter-spacing and word-spacing hanging punctuation justification (which may affect glyph selection and/or text wrapping, looping back into that step) text alignment Appendix B: Conversion to Plaintext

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

