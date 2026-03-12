# Spec Paragraph Review: Positioning — group 65/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:e2d849`)

**Source**: Issues Index (from `css-position-3.html`)
**Section ID**: `issues-index`
**Matched keywords**: position, absolute, fixed

> case 'grammar': return (text) = `${text} (within a )`; case 'type': return (text)= ` `; case 'descriptor': case 'property': return (text) = `'${text}'`; default: return; }; }; function genLinkingSyntaxes(dfn) { if(dfn.tagName != "DFN") return; const type = dfn.getAttribute('data-dfn-type'); if(!type) { console.log(` doesn't have a data-dfn-type:`, dfn); return []; } // Return a function that wraps link text based on the type const linkFormatter = linkFormatterFromType(type); if(!linkFormatter) { console.log(` has an unknown data-dfn-type:`, dfn); return []; } let ltAlts; if(dfn.hasAttribute('data-lt')) { ltAlts = dfn.getAttribute('data-lt') .split("|") .map(x= x.trim()); } else { ltAlts = [dfn.textContent.trim()]; } if(type == "type") { // lt of " ", but "foo" is the interior; // is how you write it with a for, // not or whatever. for(var i = 0; i /.exec(lt); if(match) { ltAlts[i] = match[1]; } } } let forAlts; if(dfn.hasAttribute('data-dfn-for')) { forAlts = dfn.getAttribute('data-dfn-for') .split(",") .map(x= x.trim()); } else { forAlts = ['']; } let linkingSyntaxes = []; if(!needsFor(type)) { for(const lt of ltAlts) { linkingSyntaxes.push(linkFormatter(lt)); } } if(!refusesFor(type)) { for(const f of forAlts) { linkingSyntaxes.push(linkFormatter(`${f}/${ltAlts[0]}`)) } } return [ mk.b({}, 'Possible linking syntaxes:'), mk.ul({}, ...linkingSyntaxes.map(link = { const copyLink = async () = await navigator.clipboard.writeText(link); return mk.li({}, mk.div({ class: 'link-item' }, mk.button({ class: 'copy-icon', title: 'Copy', type: 'button', _onclick: copyLink, tabindex: 0, }, mk.span({ class: 'icon' }) ), mk.span({}, link) ) ); }) ) ]; } } /* Boilerplate: script-ref-hints */ "use strict"; { let refsData = { "#absolute-position": {"displayText":"absolute position","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"absolute position","type":"dfn","url":"#absolute-position"}, "#absolute-positioning-containing-block": {"displayText":"absolute positioning containing block","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"absolute positioning containing block","type":"dfn","url":"#absolute-positioning-containing-block"}, "#fixed-position": {"displayText":"fixed position","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"fixed position","type":"dfn","url":"#fixed-position"}, "#fixed-positioning-containing-block": {"displayText":"fixed positioning containing block","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"fixed positioning containing block","type":"dfn","url":"#fixed-positioning-containing-block"}, "#initial-fixed-containing-block": {"displayText":"initial fixed containing block","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"initial fixed containing block","type":"dfn","url":"#initial-fixed-containing-block"}, "#inset-modified-containing-block": {"displayText":"inset-modified containing block","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"inset-modified containing block","type":"dfn","url":"#inset-modified-containing-block"}, "#inset-properties": {"displayText":"inset properties","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"inset properties","type":"dfn","url":"#inset-properties"}, "#position-box": {"displayText":"position box","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"position box","type":"dfn","url":"#position-box"}, "#positioned-box": {"displayText":"positioned box","export":true,"for_":[],"level":"3","normative":true,"shortname":"css-position","spec":"css-position-3","status":"local","text":"positioned box","type":"dfn","url":"#positioned-box"},

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

