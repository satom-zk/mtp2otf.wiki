# Development and Validation

[Home](https://github.com/satom-zk/mtp2otf/wiki/Home)

mtp2otf was developed with Claude and ChatGPT. AI assisted with source analysis, implementation, and inspection programs; the human developer tested application output and made acceptance decisions. The method is applicable to other Type 1 math projects, while the converter's mappings remain specific to MTPro2.

## Recover the complete source model

| Source | Information |
|---|---|
| PFB | Outlines, encoding, glyph names. |
| TFM | Advances, italic corrections, pair kerns, font dimensions, size chains, assemblies. |
| Package and font definitions | Symbol identities, family roles, skewchar, optical sizes, options. |
| Original TeX output | How those inputs interact during typesetting. |
| OpenType specification and reference fonts | Target semantics and designs for fields without direct source equivalents. |

Type 1 glyph names alone were insufficient for the Unicode mapping. Package declarations, mathematical usage, and human inspection were needed to resolve the identities. The resulting table is project-authored interoperability metadata rather than a mechanical copy of an encoding list.

The main design references were Latin Modern Math, STIX Two Math, and Cambria Math. Source preservation, format translation, and additional design choices are distinguished in [Math Constants and Design Rationale](https://github.com/satom-zk/mtp2otf/wiki/Math-Constants-and-Design-Rationale).

## Cases that shaped the implementation

| Case | Finding | Result |
|---|---|---|
| Ordinary spacing | Advance, italic correction, and pair kern serve different roles. | Preserve TFM advances and MATH italic corrections; express ordinary corrections through GPOS. |
| Accent coordinates | A positive-advance bar had inherited a zero-advance attachment coordinate. | Correct the attachment in its own coordinate system. |
| Baseline drops | Next-style TFM dimensions require conversion to the parent em. | Derive drops from the script symbol TFM and package ratio. |
| Primes | Raw and superscript input follow different paths. | Supply compatibility forms while retaining native scriptscript designs. |
| Extenders | A recipe-end extender becomes an internal part when repeated. | Preserve both joining ends and check repeated and omitted-extender joins. |
| Curly brace contact | The suspicious contact also appeared in original Type 1 output. | Retain the source shape. |
| Specimen alphabets | Text-font glyphs were being shown as math-font examples. | Use explicit mathematical alphabets and check PDF font resources. |

The [spacing page](https://github.com/satom-zk/mtp2otf/wiki/Spacing-and-Engine-Behavior) explains the TFM-to-GPOS relationship. The design reference records the formulas and focused Word comparisons, including upper limits, script shifts, accents, skewed fractions, and stretch stacks.

## Three levels of validation

**Source comparison** checks identities, metrics, and constructions against the original inputs. An independent input calculation is stronger evidence than comparing a builder with its own report.

**Font inspection** reopens the serialized OTF and TTF and checks cmap, naming, MATH, layout tables, and metrics. Outline conversion also requires checking origins and contour geometry.

**Application comparison** tests original Type 1, Word, LuaLaTeX, and XeLaTeX output. Small examples isolate one change; broader specimens check surrounding behavior. PDF font resources identify fallback, while coordinates and raster inspection reveal placement and shape.

Word output was supplied by the human developer. The retained PDFs identify Word for Microsoft 365 but not its exact build. Earlier returned Lua regressions used LuaHBTeX 1.18.0. These records establish the tested scope; they do not describe every later application version.

## Reusing the method

Start with an original-format specimen and explicit preservation goals. Resolve source identities before implementing substitutions. Change one behavior at a time and keep unchanged controls. Record the source files, font hashes, application versions, and output used for each decision.

The build's local snapshots under `build/<edition>/` record policy, source relationships, and MATH values. Preserve them with the relevant fonts for a development comparison. The public specimens remain concise examples of actual output.
