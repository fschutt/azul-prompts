# Spec Paragraph Review: Containing Block — group 25/80

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:1eed60`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: containing block, initial containing block

> The containing block of the root element . The initial containing block establishes a block formatting context . See CSS2.1§10.1 (https://www.w3.org/TR/CSS2/visudet.html#containing-block-details) for continuous media (https://www.w3.org/TR/mediaqueries-5/#continuous-media) ; and [CSS-PAGE-3] for paged media (https://www.w3.org/TR/mediaqueries-5/#paged-media) for its position and dimensions. formatting context A formatting context is the environment into which a set of related boxes are laid out. Different formatting contexts lay out their boxes according to different rules. For example, a flex formatting context (https://www.w3.org/TR/css-flexbox-1/#flex-formatting-context) lays out boxes according to the flex layout (https://www.w3.org/TR/css-flexbox-1/#flex-layout) rules [CSS-FLEXBOX-1] , whereas a block formatting context lays out boxes according to the block-and-inline layout rules [CSS2] . Additionally, some types of formatting contexts interleave and co-exist: for example, an inline formatting context exists within and interacts with the block formatting context of the element that establishes it, and a ruby container (https://www.w3.org/TR/css-ruby-1/#ruby-container) overlays a ruby formatting context (https://www.w3.org/TR/css-ruby-1/#ruby-formatting-context) over the inline formatting context in which its ruby base container (https://www.w3.org/TR/css-ruby-1/#ruby-base-container-box) participates. A box either establishes a new independent formatting context or continues the formatting context of its containing block. In some cases, it might additionally establish a new (non-independent) co-existing formatting context. Unless otherwise specified, however, establishing a new formatting context creates an independent formatting context . The type of formatting context established by the box is determined by its inner display type . E.g. a grid container (https://www.w3.org/TR/css-grid-2/#grid-container) establishes a new grid formatting context (https://www.w3.org/TR/css-grid-2/#grid-formatting-context) , a ruby container (https://www.w3.org/TR/css-ruby-1/#ruby-container) establishes a new ruby formatting context (https://www.w3.org/TR/css-ruby-1/#ruby-formatting-context) , and a block container can establish a new block formatting context and/or a new inline formatting context .

## Spec Paragraph 2 (tag: `containing-block:99866f`)

**Source**: Appendix A: Glossary (from `css-display-3.html`)
**Section ID**: `glossary`
**Matched keywords**: containing block, initial containing block

> An element whose content is outside the scope of the CSS formatting model, such as an image or embedded document. For example, the content of the HTML img element is often replaced by the image that its src attribute designates. Replaced elements often have natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) . For example, a bitmap image has a natural width and a natural height specified in absolute units (from which the natural ratio can obviously be determined). On the other hand, other objects may not have any natural dimensions (for example, a blank HTML document). See [css-images-3] . User agents may consider a replaced element to not have any natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) if it is believed that those dimensions could leak sensitive information to a third party. For example, if an HTML document changed natural size depending on the user’s bank balance, then the UA might want to act as if that resource had no natural dimensions . The content of replaced elements is not considered in the CSS formatting model; however, their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) are used in various layout calculations. Replaced elements always establish an independent formatting context . A non-replaced element is one that is not replaced , i.e. whose rendering is dictated by the CSS model. containing block A rectangle that forms the basis of sizing and positioning for the boxes associated with it. Notably, a containing block is not a box (it is a rectangle), however it is often derived from the dimensions of a box . Each box is given a position with respect to its containing block , but it is not confined by this containing block ; it can overflow (https://www.w3.org/TR/css-overflow-3/#overflow) . The phrase “a box’s containing block” means “the containing block in which the box lives,” not the one it generates. In general, the edges (https://www.w3.org/TR/css-box-4/#box-box-edge) of a box act as the containing block for descendant boxes; we say that a box “establishes” the containing block for its descendants. If properties of a containing block are referenced, they reference the values on the box that generated the containing block . (For the initial containing block , values are taken from the root element unless otherwise specified.) See [CSS2] Section 9.1.2 (https://www.w3.org/TR/CSS2/visuren.html#containing-block) and Section 10.1 (https://www.w3.org/TR/CSS2/visudet.html#containing-block-details) and CSS Positioned Layout 3 § 2.1 Containing Blocks of Positioned Boxes (https://www.w3.org/TR/css-position-3/#def-cb) for details.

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

