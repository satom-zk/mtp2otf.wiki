# Spacing and Engine Behavior

[Home](https://github.com/satom-zk/mtp2otf/wiki/Home)

The font stores advances, italic corrections, and ordinary pair adjustments separately. The application decides how these records participate in a mathematical structure.

## The source contract

For a directly imported, untransformed source glyph:

| Quantity | Storage | Role |
|---|---|---|
| TFM `CHARWD` | `hmtx` advance | Base horizontal advance. |
| TFM `CHARIC` | MATH ItalicsCorrection | Slant-related correction available to math layout. |
| Ordinary left `CHARIC` | GPOS ordinary-adjacency layer | First contribution to eligible ordinary adjacency. |
| Ordinary TFM pair kern | GPOS pair layer | Additional adjustment for the particular pair. |

The intended source ordinary advance is:

```text
CHARWD(left) + CHARIC(left) + TFMkern(left, right)
```

A missing pair kern contributes zero; it does not remove the italic correction. Declared skewchar pairs serve accent placement and are excluded from ordinary pair kerning. Scripts, primes, and accents follow separate paths. Derived glyphs must transform metrics along with their outlines.

This structure avoids putting italic correction permanently into the advance. Such a change would also affect contexts in which the engine already uses MATH italic correction.

## TFM kern becomes OpenType GPOS

TFM stores a pair-specific horizontal adjustment. The original TeX engine reads it during math layout. In the converted font, **GPOS** (Glyph Positioning) stores the corresponding pair-positioning rules, selected through the OpenType **`kern` feature**. `kern` is the feature name here; it is not a separate legacy `kern` table, nor the MATH `MathKernInfo` structure used for script positioning.

mtp2otf implements the ordinary-spacing formula as two cumulative GPOS layers: left italic correction and source TFM pair kern. This preserves their separate meanings and includes italic correction even when no pair kern exists. MATH italic correction remains available for script placement.

“TFM-compatible” describes the preserved metrics and the intended ordinary-spacing result. It does not mean every application runs TeX's algorithm. Word can split an equation into runs; LuaTeX can process math outside the normal text shaper. Either can prevent a stored pair adjustment from taking effect.

Word's GPOS path is the primary application target and was checked against source data and rendered output. Differences in another engine's processing do not invalidate those results. The tested scope includes Word's remaining run-boundary limitations.

## Preamble-only shaping test

The same result was observed with LuaHBTeX 1.17.0 / luaotfload 3.23 and with LuaHBTeX 1.18.0 / luaotfload 3.29:

| Setup | Result |
|---|---|
| Direct unicode-math; then `Kerning=On` | Identical tested math output. |
| `Renderer=Node` and `Kerning=On` | Ordinary pairs unchanged; script and prime dimensions changed. |
| An additional post-math shaping pass | No further visible change. |
| Glyph reactivation and replacement of intervening italic-correction kerns | Ordinary pair adjustments applied; the Node-renderer differences remained. |

The last case applies positioning through the font loader, but changes the standard math layout and leaves nested-list handling unverified.

## Placement beyond ordinary pairs

Accent attachment uses source widths, italic correction, and skew information. Upper limits and script shifts require explicit choices where TeX styles and OpenType fields do not correspond one-to-one. Prime forms combine source optical designs with compatibility transformations. Their formulas and bounded acceptance are documented in [Math Constants and Design Rationale](https://github.com/satom-zk/mtp2otf/wiki/Math-Constants-and-Design-Rationale).

A visual comparison should keep the same input structure. A literal `a/b` does not test a structured skewed fraction; a raw prime does not necessarily take the same path as an explicit superscript. Check font identity, structure, and size before attributing a difference to a constant.
