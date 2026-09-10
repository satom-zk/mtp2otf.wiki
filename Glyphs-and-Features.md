# Glyphs and Features

[Home](https://github.com/satom-zk/mtp2otf/wiki/Home)

## Full and Lite

Full and Lite have separate installation identities. Lite preserves its source coverage; the donor does not fill Full-only mathematical symbols.

## Where the glyphs come from

| Glyph group | Main source |
|---|---|
| Mathematical italic and bold italic, non-Latin-shaped Greek, symbols, extensible parts | MTPro2 |
| Upright Latin | Selected Regular donor |
| Mathematical bold upright Latin and digits | Selected Bold donor |

The default donors are Nimbus Roman Regular and Bold. Donor outlines and advances are normalized to the output em. Optional text coverage varies with the selected pair; mathematical source roles remain fixed.

## Scripts and accents

Where the source supplies optical script designs, the converter imports them as OpenType script alternatives. Scaling a design intended for small sizes differs from simply shrinking the text design.

Horizontal accent attachment for source math alphabets is based on `(WD + IC) / 2 + skew kern`. Combining accents and derived glyphs follow their own coordinate transformations.

Vertical placement uses a common `AccentBaseHeight`. The reviewed comparison shows that its closeness to Type 1 depends on the base glyph. The font stores `FlattenedAccentBaseHeight`, but has no dedicated `flac` substitution for flattened accents. See the [provenance page](https://github.com/satom-zk/mtp2otf/wiki/Math-Constants-and-Design-Rationale) for the formulas and evidence.

## Primes

Prime handling supplies a raised base, an adjusted first-script form, native scriptscript optical forms, repeated forward primes, and contextual forms for Word. This is an explicit compatibility design rather than a direct copy of TFM values. Its formulas, reference comparisons, and limitations are documented in [MATH provenance](https://github.com/satom-zk/mtp2otf/wiki/Math-Constants-and-Design-Rationale).

## Delimiters and extensible symbols

MATH stores designed size variants and constructions assembled from parts. The engine chooses variants and overlap using those records. Repeatable parts retain both connector lengths, including at recipe boundaries; the build checks repeated and omitted-extender joins.

For the investigated central contact in a large curly brace, comparison with high-resolution Type 1 output supported retaining the original shape. This conclusion concerns that source feature, not every possible join in every engine.

## Bars and vectors

The standard Unicode bar and vector accent paths use fixed forms. Private-use U+E286 provides a finite width ladder; U+E287 provides an extensible assembly.

Typing `\overrightarrow` or `\wideoverbar` does not automatically select these private-use forms. The rule drawn for `\overline` is a separate layout operation.

## Swash z

Both editions expose swash z through `cv01` and U+E000. The default mathematical italic z is unchanged. U+E000 is a font-specific private-use mapping.
