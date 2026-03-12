# Spec Paragraph Review: Display Property — group 223/229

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

## Spec Paragraph 1 (tag: `display-property:a57217`)

**Source**: Recent Changes (from `css-text-3.html`)
**Section ID**: `recent-changes`
**Matched keywords**: display

> An opening bracket , or quote , or ideographic space at the start of the first formatted line (https://www.w3.org/TR/css-pseudo-4/#first-formatted-line) of an element hangs . This applies to all characters in the Unicode categories Ps, Pf, Pi plus the ASCII quote marks U+0027 ' APOSTROPHE and U+0022 " QUOTATION MARK plus the ASCII quote marks U+0027 ' APOSTROPHE and U+0022 " QUOTATION MARK and the IDEOGRAPHIC SPACE U+3000 . Define that distribute computes to inter-character , rather than merely behave the same; allow distribute to be implemented as a legacy value alias (https://www.w3.org/TR/css-cascade-5/#css-legacy-value-alias) , since this is easier for some engines and does not matter for compatibility. ( Issue 6156 , Issue 7322 ) Clarify that language-specific hyphenation rules also apply to explicit hyphenation opportunities . ( Issue 5973 ) Words are only hyphenated where there are characters inside the word that explicitly suggest hyphenation opportunities . The UA must use the appropriate language-specific hyphenation character(s) and should apply any appropriate spelling changes just as for automatic hyphenation at the same point. Define match-parent on the root element (https://www.w3.org/TR/css-display-3/#root-element) to compute to start instead of computing against the principal writing mode (https://www.w3.org/TR/css-writing-modes-4/#principal-writing-mode) . ( Issue 6542 ) Make authoring advice regarding text-transform a normative recommendation. ( Issue 8279 ) Note: The text-transform property only affects the presentation layer; correct casing for semantic purposes is expected to be represented in the source document. Advisement: Authors must not rely on text-transform for semantic purposes; rather the correct casing and semantics should be encoded in the source document text and markup. In addition there have been some minor editorial fixes. Older Changes See also earlier list of changes (https://www.w3.org/TR/2020/CR-css-text-3-20201222/#changes) covering the 2020 and 2019 Working Drafts prior to that Candidate Recommendation and the Disposition of Comments covering all comments between 2013 and 2020. Conformance Document conventions Conformance requirements are expressed with a combination of

## Spec Paragraph 2 (tag: `display-property:757b3a`)

**Source**: 7.2. Tracking: the letter-spacing property (from `css-text-3.html`)
**Section ID**: `letter-spacing-property`
**Matched keywords**: display

> < p a < span bb </ span c </ p a b b c This further implies that applying letter-spacing to an element containing only a single character has no effect on the rendered result: p { letter-spacing : 1 em ; } span { letter-spacing : 2 em ; } < p a < span b </ span c </ p a b c Since letter spacing is inserted after RTL reordering, the letter spacing applied to the inner span below likewise has no effect, since after reordering the "c" doesn’t end up next to "א": p { letter-spacing : 1 em ; } span { letter-spacing : 2 em ; } <!-- abc followed by Hebrew letters alef (א), bet (ב) and gimel (ג) -- <!-- Reordering will display these in reverse order. -- < p ab < span cא </ span בג </ p a b c א ב ג Letter spacing ignores invisible zero-width formatting characters (such as those from the Unicode Cf category). Spacing must be added as if those characters did not exist in the document. For example, letter-spacing applied to A &#x200B; B is identical to AB , regardless of where any element boundaries might fall. When the effective spacing between two characters is not zero (due to either justification or a non-zero value of letter-spacing ), user agents should not apply optional ligatures, i.e. those that are not defined as required for fundamentally correct glyph shaping. However, ligatures and other font features specified via the low-level font-feature-settings (https://www.w3.org/TR/css-fonts-4/#propdef-font-feature-settings) property take precedence over this rule. See CSS Fonts Module Level 3 § feature-precedence (https://www.w3.org/TR/css-fonts-3/#feature-precedence) . For example, if the word “filial” is letter-spaced, an “fi” ligature should not be used as it will prevent even spacing of the text. filial vs ﬁlial Note: In OpenType, required ligatures are expected to be associated to the rlig feature. All other ligatures are therefore considered optional. In some cases, however, UA or platform heuristics apply additional ligatures in order to handle broken fonts; this specification does not define or override such exceptional handling. 7.2.1. Cursive Scripts If it is able, the UA may apply letter spacing to cursive scripts by translating the total extra space to be distributed to a run of such letters into some form of cursive elongation (or compression, for negative tracking values) for that run that results in an equivalent total expansion (or compression) of the run. Otherwise, if the UA cannot expand text from a cursive script without breaking its cursive connections,

## Spec Paragraph 3 (tag: `display-property:ea5e83`)

**Source**: 7.2. Tracking: the letter-spacing property (from `css-text-3.html`)
**Section ID**: `letter-spacing-property`
**Matched keywords**: display

> p { letter-spacing : 1 em ; } span { letter-spacing : 2 em ; } <!-- abc followed by Hebrew letters alef (א), bet (ב) and gimel (ג) -- <!-- Reordering will display these in reverse order. -- < p ab < span cא </ span בג </ p a b c א ב ג Letter spacing ignores invisible zero-width formatting characters (such as those from the Unicode Cf category). Spacing must be added as if those characters did not exist in the document. For example, letter-spacing applied to A &#x200B; B is identical to AB , regardless of where any element boundaries might fall. When the effective spacing between two characters is not zero (due to either justification or a non-zero value of letter-spacing ), user agents should not apply optional ligatures, i.e. those that are not defined as required for fundamentally correct glyph shaping. However, ligatures and other font features specified via the low-level font-feature-settings (https://www.w3.org/TR/css-fonts-4/#propdef-font-feature-settings) property take precedence over this rule. See CSS Fonts Module Level 3 § feature-precedence (https://www.w3.org/TR/css-fonts-3/#feature-precedence) . For example, if the word “filial” is letter-spaced, an “fi” ligature should not be used as it will prevent even spacing of the text. filial vs ﬁlial Note: In OpenType, required ligatures are expected to be associated to the rlig feature. All other ligatures are therefore considered optional. In some cases, however, UA or platform heuristics apply additional ligatures in order to handle broken fonts; this specification does not define or override such exceptional handling. 7.2.1. Cursive Scripts If it is able, the UA may apply letter spacing to cursive scripts by translating the total extra space to be distributed to a run of such letters into some form of cursive elongation (or compression, for negative tracking values) for that run that results in an equivalent total expansion (or compression) of the run. Otherwise, if the UA cannot expand text from a cursive script without breaking its cursive connections, it must not apply spacing between any pair of that script’s typographic letter units at all (effectively treating each word as a single typographic letter unit for the purpose of letter-spacing). Both cases will result in an effective spacing of zero between such letters; however the former will preserve the sense of stretching out the text. Below are some appropriate and inappropriate examples of spacing out Arabic text. — Original text BAD Even distribution of space between each letter. Notice this breaks cursive joins!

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

