# Spec Paragraph Review: Height Calculation — paragraph 37/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: height, content height

> < article style = "height:auto; min-height: min-content;" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article In this case, the percentage on the <aside won’t normally resolve, because the containing block’s height is auto (and thus depends on the size of its contents). Instead it behaves as auto , resulting in a height of 150px for the <aside , and an initial height of 180px for the <article The min-height doesn’t change this; height: min-content; acts similarly to height: auto; and results in the same sizes. < article style = "height:100px; min-height: min-content;" < aside style = "height: 200%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article This is a variation on the first code block, and follows a similar path; the <aside initially wants to compute to 200px tall (200% of the 100px containing block height). When we calculate the effects of min-height , the percentage behaves as auto , causing it to become 150px tall, and the total min-content height of the containing block to be 180px tall. Since this is larger than 100px, the <article gets clamped to 180px, the percentage resolves against this new height, and the <aside ends up being 360px tall, overflowing the <article 5.2.2. Compressible Replaced Elements In addition to the replaced elements listed in HTML§14.4 [HTML] , the following HTML elements are also considered to be replaced elements for the purpose of the percentage-sized replaced element rule above, and can have their min-content contribution compressed when their width / height or max-width / max-height is expressed with a cyclic percentage size: input with any type that is not "button-like";

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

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

