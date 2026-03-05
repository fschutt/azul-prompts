# Spec Paragraph Review: Margin Collapsing — paragraph 1/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Margin Collapsing** (id: `margin-collapsing`): Vertical margin collapse rules

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: escape, through

> When a box establishes an independent formatting context (whether that formatting context is of the same type as its parent or not), it essentially creates a new, independent layout environment: except through the sizing of the box itself, the layout of its descendants is (generally) not affected by the rules and contents of the formatting context outside the box, and vice versa. For example, in a block formatting context , floated boxes affect the layout of surrounding boxes. But their effects do not escape their formatting context : the box establishing their formatting context grows to fully contain them, and floats from outside that box are not allowed to protrude into and affect the contents inside the box. As another example, margins do not collapse across formatting context boundaries. Exclusions are able to affect content across independent formatting context boundaries. (At time of writing, they are the only layout feature that can.) [CSS3-EXCLUSIONS] Certain properties can force a box to establish an independent formatting context in cases where it wouldn’t ordinarily. For example, making a box out-of-flow causes it to blockify as well as to establish an independent formatting context . As another example, certain values of the contain property can cause a box to establish an independent formatting context . Turning a block into a scroll container will cause it to establish an independent formatting context ; however turning a subgrid into a scroll container will not— it continues to act as a subgrid, with its contents participating in the layout of its parent grid container . A block box that establishes an independent formatting context establishes a new block formatting context for its contents. In most other cases, forcing a box to establish an independent formatting context is a no-op— either the box already establishes an independent formatting context (e.g. flex containers ), or it’s not possible to establish a totally independent new formatting context on that type of box

**Full spec**: https://www.w3.org/TR/CSS22/box.html#collapsing-margins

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

