# Spec Paragraph Review: Containing Block — group 14/80

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:c44cd2`)

**Source**: 7.3.2. Auto-sizing Block Containers in Orthogonal Flows (from `css-writing-modes-4.html`)
**Section ID**: `auto-multicol`
**Matched keywords**: containing block, initial containing block, ancestor

> the min-content inline size (https://www.w3.org/TR/css-sizing-3/#min-content-inline-size) of the box max-content the max-content inline size (https://www.w3.org/TR/css-sizing-3/#max-content-inline-size) of the box constraint the inline-axis size that would stretch fit (https://www.w3.org/TR/css-sizing-3/#stretch-fit) into to the smallest of the available space (https://www.w3.org/TR/css-sizing-3/#available) : the containing block’s size if that is fixed, else the size represented by the containing block’s inner max size (https://www.w3.org/TR/css-sizing-3/#max-width) (if that is fixed) floored by its inner min size (https://www.w3.org/TR/css-sizing-3/#min-width) (if that is fixed) the nearest ancestor scrollport (https://www.w3.org/TR/css-overflow-3/#scrollport) ’s inner size if that is fixed, else / capped by its inner max size (https://www.w3.org/TR/css-sizing-3/#max-width) if that is fixed, floored by its inner min size (https://www.w3.org/TR/css-sizing-3/#min-width) if that is fixed the initial containing block’s size Note that this requirement automatically triggers multi-column flow on all block containers. This is so that overflowing content, instead of continuing off the side of the containing block, is wrapped into columns in the flow direction of the containing block, thus avoiding T-shaped documents. Authors can control the inline size of these columns by setting column-width (https://www.w3.org/TR/css3-multicol/#propdef-column-width) , or disable this behavior by setting the inline size property to a non- auto (https://www.w3.org/TR/css-sizing-3/#valdef-width-auto) value such as max-content (https://www.w3.org/TR/css-sizing-3/#valdef-width-max-content) . If column-count (https://www.w3.org/TR/css3-multicol/#propdef-column-count) is not auto (https://www.w3.org/TR/css3-multicol/#valdef-column-count-auto) and column-width (https://www.w3.org/TR/css3-multicol/#propdef-column-width) is auto , calculate the used column-width with the same formula, except replace constraint with constraint − ( column-count − 1) × column-gap (https://www.w3.org/TR/css3-multicol/#propdef-column-gap) . If column-count (https://www.w3.org/TR/css3-multicol/#propdef-column-count) and column-width (https://www.w3.org/TR/css3-multicol/#propdef-column-width) are both non- auto (https://www.w3.org/TR/css3-multicol/#valdef-column-count-auto) , the used column-width is the computed column-width .

## Spec Paragraph 2 (tag: `containing-block:75d635`)

**Source**: 9.1.3.1. Full-width Characters (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-fullwidth`
**Matched keywords**: containing block, initial containing block, viewport

> ２ ０ １ ０ 年 ２ 月 23 日 Properties that affect glyph selection, such as the font-variant (https://www.w3.org/TR/css-fonts-3/#propdef-font-variant) and font-feature-settings (https://www.w3.org/TR/css-fonts-3/#propdef-font-feature-settings) properties defined in [CSS3-FONTS] , can potentially affect the selection of variants for characters included in combined text runs. Authors are advised to use these properties with care when text-combine-upright is also used. 10. Privacy and Security Considerations This specification introduces no new privacy leaks, or security considerations beyond “implement it correctly”. Changes Changes since the May 2018 CSS Writing Modes Module Level 4 Candidate Recommendation (https://www.w3.org/TR/2018/CR-css-writing-modes-4-20180524) Clarified that propagation of the principal writing mode from the body element to the initial containing block and viewport does affect the used value on root element as well, but not its computed value. Also, optionally allow propagating text-orientation as well. This change was also applied to level 3. ( Issue 3066 ) Clarified that white space within— particularly at the start/end of— a text-combine-upright combined text sequence is processed the same way as in an inline block. ( Issue 4139 ) This change was also applied to level 3. When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally (ignoring letter-spacing (https://www.w3.org/TR/css-text-3/#propdef-letter-spacing) and any forced line breaks, but using the specified font settings), similar to the contents of an inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) box with a horizontal writing mode and a line-height (https://www.w3.org/TR/CSS21/visudet.html#propdef-line-height) of 1em . Any document white space (https://www.w3.org/TR/css-text-3/#white-space) included at the start/end of the combined text is processed (https://www.w3.org/TR/css-text-3/#white-space-processing) [CSS-TEXT-3] as at the start/end of such an inline block. New in Level 4 This module is simply a copy of the 2015 Candidate Recommendation of CSS Writing Modes Level 3 (https://www.w3.org/TR/2015/CR-css-writing-modes-3-20151215/) . The difference from the current CSS Writing Modes Level 3 (https://www.w3.org/TR/css-writing-modes-3/) is the set of features that were deferred from Level 3 due to later implementation uptake: Re-introduced sideways-lr and sideways-rl values of writing-mode

## Spec Paragraph 3 (tag: `containing-block:631e47`)

**Source**: 9.1.3.1. Full-width Characters (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-fullwidth`
**Matched keywords**: containing block, initial containing block, viewport

> date { text-combine-upright: digits 2; text-transform: full-width; } Suppose this style rule is applied to a date such as. <date 2010年2月23日</date The "2010" is too long to be combined (4 digits), but the "2" and "23" will be affected. Since "23" is more than one typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) , it will not be affected by text-transform: full-width (https://www.w3.org/TR/css-text-3/#propdef-text-transform) . However since the "2" is only one typographic character unit , it will be transformed to a fullwidth "２". Since the "2010" was not combined, its digits, too, will be transformed to fullwidth "２０１０"; and being fullwidth, they will be typeset upright, giving the following result: ２ ０ １ ０ 年 ２ 月 23 日 Properties that affect glyph selection, such as the font-variant (https://www.w3.org/TR/css-fonts-3/#propdef-font-variant) and font-feature-settings (https://www.w3.org/TR/css-fonts-3/#propdef-font-feature-settings) properties defined in [CSS3-FONTS] , can potentially affect the selection of variants for characters included in combined text runs. Authors are advised to use these properties with care when text-combine-upright is also used. 10. Privacy and Security Considerations This specification introduces no new privacy leaks, or security considerations beyond “implement it correctly”. Changes Changes since the May 2018 CSS Writing Modes Module Level 4 Candidate Recommendation (https://www.w3.org/TR/2018/CR-css-writing-modes-4-20180524) Clarified that propagation of the principal writing mode from the body element to the initial containing block and viewport does affect the used value on root element as well, but not its computed value. Also, optionally allow propagating text-orientation as well. This change was also applied to level 3. ( Issue 3066 ) Clarified that white space within— particularly at the start/end of— a text-combine-upright combined text sequence is processed the same way as in an inline block. ( Issue 4139 ) This change was also applied to level 3. When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally (ignoring letter-spacing (https://www.w3.org/TR/css-text-3/#propdef-letter-spacing) and any forced line breaks, but using the specified font settings), similar to the contents of an inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) box with a horizontal writing mode and a line-height (https://www.w3.org/TR/CSS21/visudet.html#propdef-line-height) of 1em .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

