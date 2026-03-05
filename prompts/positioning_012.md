# Spec Paragraph Review: Positioning — paragraph 12/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: 9.1. With a Grid Container as Containing Block (from `css-grid-1.html`)
**Section ID**: `abspos-items`
**Matched keywords**: position, relative, absolute, offset, top, right, bottom, left

> .grid { grid: 1fr 1fr 1fr 1fr / 10rem 10rem 10rem 10rem; /* 4 equal-height rows filling the grid container , 4 columns of ''10rem'' each */ justify-content: center; /* center the grid horizontally within the grid container */ position: relative; /* Establish abspos containing block */ } .abspos { grid-row-start: 1; /* 1st grid row line = top of grid container */ grid-row-end: span 2; /* 3rd grid row line */ grid-column-start: 3; /* 3rd grid col line */ grid-column-end: auto; /* right padding edge */ /* Containing block covers the top right quadrant of the grid container */ position: absolute; top: 70px; bottom: 40px; left: 100px; right: 30px; } Note: Grids and the grid-placement properties are flow-relative , while the offset properties ( left , right , top , and bottom ) are physical , so if the direction or writing-mode properties change, the grid will transform to match, but the offsets won’t. Instead of auto-placement, an auto value for a grid-placement property contributes a special line to the placement whose position is that of the corresponding padding edge of the grid container (the padding edge of the scrollable area, if the grid container overflows). These lines become the first and last lines (0th and -0th) of the augmented grid used for positioning absolutely-positioned items. Note: Thus, by default, the absolutely-positioned box’s containing block will correspond to the padding edges of the grid container , as it does for block containers . Absolute positioning occurs after layout of the grid and its in-flow contents, and does not contribute to the sizing of any grid tracks or affect the size/configuration of the grid in any way. If a grid-placement property refers to a non-existent line either by explicitly specifying such a line or by spanning outside of the existing implicit grid ,

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

