# Spec Paragraph Review: Display Property — paragraph 32/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Display Property** (id: `display-property`): Box generation and display types

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2423 lines)

## Spec Paragraph to Verify

**Source**: Appendix C: Box Construction Guidelines for Spec Authors (from `css-display-3.html`)
**Section ID**: `box-guidelines`
**Matched keywords**: display, block-level, inline-level, principal box, anonymous

> Boxes which blockify their contents can’t directly contain inline-level content; any boxes or text sequences generated within such an element must be blockified or wrapped in an anonymous block container . Boxes which inlinify their contents can’t directly contain block-level boxes; any boxes generated within such an element must be inline-level . Boxes that fundamentally cannot establish an independent formatting context (such as non-replaced inlines) must not be asked to establish an independent formatting context . Blockify them first, or otherwise change their box type to one that can establish an independent formatting context . Acknowledgments We would like to thank the many people who have attempted to separate out the disparate details of box generation over the years, most particularly Bert Bos, whose last attempt with display-model and display-role didn’t get anywhere, but primed us for the current spec; Anton Prowse, whose relentless assault on CSS2.1 Chapter 9 forced some order out of the chaos; and Oriol Brufau, who teased apart dozens of fine distinctions and errors in this spec. Honorable mentions also go to David Baron, Mats Palmgren, Ilya Streltsyn, and Boris Zbarsky for their feedback. Changes Changes Since 2020 Candidate Recommendation A Disposition of Comments since the 19 May 2020 Candidate Recommendation is available. Changes since the 19 May 2020 Candidate Recommendation include: Renamed “text run” to “ text sequence ”. ( Issue 7768 ) Defined root element and clarified its layout as a block-level in § 2.8 The Root Element’s Principal Box and the definition of initial containing block . ( PR 8095 , Issue 7207 , Issue 6480 , Issue 7786 ) Pulled in the order property definition from [CSS-FLEXBOX-1] , since it also applies to grid items . ( Issue 5865 ) Imported the visibility property definition from [CSS2] and updated it to be more thorough and complete.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#display-prop, https://www.w3.org/TR/css-display-3/

## Instructions

1. Read the source files above
2. Find the code that implements (or should implement) what this paragraph describes
3. Check:
   - Is the requirement from this paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraph handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

