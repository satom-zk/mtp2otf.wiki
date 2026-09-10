# Math Constants and Design Rationale

[Home](https://github.com/satom-zk/mtp2otf/wiki/Home)

This page documents all **56 MathConstants**, the separate `MinConnectorOverlap` field, and the prime compatibility design in MTPro2 Math. It identifies the inputs, current formulas, recorded rationale, and limits of the available evidence.

The tables distinguish source parameters, derived formulas, and OpenType design choices. Rendering decisions were checked against original Type 1 output and the recorded Word and TeX tests.

## Sources and notation

The implementation references are [math_constants.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/math_constants.py), [source_policy.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/source_policy.py), and [build.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/build.py). The tables use fontTools field names; the OpenType specification uses initial lowercase letters for the same fields.

Full and Lite use the same constants calculation. Selecting another Roman donor does not replace these inputs with donor metrics. Fixed values below are expressed in the current output units; they are not automatically rescaled by `compute()` when its `quad` argument changes.

| Classification | Meaning |
|---|---|
| Direct | A corresponding source parameter, converted to output units. |
| Derived | A formula applied to source measurements. |
| Policy | A choice not uniquely determined by the source, even when its operands come from TFM. |
| Fixed | A result stored as a literal in the current code. This includes values chosen from reference fonts or reference ratios. Numerical provenance and runtime acceptance are assessed separately. |

| Symbol | Definition |
|---|---|
| `U` | Output units per em; the current builder sets `1000`. |
| `R(x)` | Python `round(x)`: nearest integer, with ties to even. |
| `S(i)` | `R(fontdimen i of mt2syt.tfm × U)`. The parser reads TFM dimensions as em ratios. |
| `E(i)` | `R(fontdimen i of mt2exa.tfm × U)`. |
| `F(i)` | Unrounded fontdimen i of `mt2sys.tfm`, in em units. |
| `X` | `S(5)`, the symbol font's x-height. |
| `T` | `E(8)`, the extension font's default rule thickness. |
| `r` | `defaultscriptratio` from the local `mtpro2.sty`. |
| `q` | `defaultscriptscriptratio` from the same file. |
| `H(c)` | `R((CHARHT(c) + CHARDP(c)) × U)` in `mt2exa.tfm`. |
| `D` | `(H(0x50) + H(0x58)) // 2`, the midpoint between the text and first display summation sizes. |

`//` denotes integer floor division. Operation order matters: `T + T // 4` is not interchangeable with `R(1.25 × T)`. Source parsing passes through floating-point representations in places; reproducing the exact result requires the same parsing and rounding path. All outputs are font units except the two script percentages and the radical degree percentage.

The main comparison fonts are Latin Modern Math, STIX Two Math, and Cambria Math. Noto is cited for its written explanation of specific OpenType mechanisms.

For field semantics and suggested formulas, see the [OpenType MATH specification](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). Appendix C of the [unicode-math manual](https://texdoc.org/serve/unicode-math/0) lists the legacy TFM font dimensions. This page records mtp2otf's choices rather than reproducing a table of evaluated MTPro2 source metrics.

## 1. General constants, scaling, and accent thresholds

| Constant | Current formula or value | Source / classification | Rationale and qualification |
|---|---|---|---|
| `ScriptPercentScaleDown` | `R(100 × r)` | `mtpro2.sty`, direct policy extraction | Preserve the package's default script ratio; this is not a TFM fontdimen. |
| `ScriptScriptPercentScaleDown` | `R(100 × q)` | `mtpro2.sty`, direct policy extraction | Obtain the second-level ratio from the same primary source. |
| `DelimitedSubFormulaMinHeight` | `D` | `mt2exa.tfm`, policy | Match the operator threshold for Word compatibility; not a copy of `delim1`. |
| `DisplayOperatorMinHeight` | `D` | `mt2exa.tfm`, derived policy | Place the threshold between the original text and first display summation sizes. Choosing the midpoint is project policy. |
| `MathLeading` | `154` | Fixed; see §9 | Same value as Latin Modern Math. Retained after Word automatic-line-spacing tests, with fixed-spacing controls. |
| `AxisHeight` | `S(22)` | `mt2syt.tfm`, direct | Preserve `axis_height`. |
| `AccentBaseHeight` | `477` | Fixed; see §9 | A common accent-raising threshold. Retained after AC comparisons; one threshold cannot match all source box-to-ink relationships. |
| `FlattenedAccentBaseHeight` | `656` | Fixed; see §9 | A stored flattening threshold. The current font has no dedicated `flac` substitution. |

The two operator thresholds have distinct meanings in the specification. Setting them equal addresses Microsoft's use of `DelimitedSubFormulaMinHeight` for operator selection, as described in [Noto Math's design guide](https://github.com/notofonts/math/blob/main/documentation/building-math-fonts/index.md#displayoperatorminheight). That guide does not prescribe mtp2otf's midpoint formula.

One pair of scale percentages cannot preserve every size-dependent font selection made by the original TeX setup. The builder selects the package defaults for the font-wide MATH values.

## 2. Subscripts and superscripts

| Constant | Current formula or value | Source / classification | Rationale and qualification |
|---|---|---|---|
| `SubscriptShiftDown` | `S(17)` | `mt2syt.tfm`, direct with selection | Use `sub2` as the common subscript shift. |
| `SubscriptTopMax` | `R(4 × X / 5)` | `mt2syt.tfm`, derived | Bound the subscript top using the suggested x-height ratio. |
| `SubscriptBaselineDropMin` | `R(F(19) × r × U)` | `mt2sys.tfm` and `mtpro2.sty`, derived policy | Convert next-style `sub_drop` into the first-level parent em; verified on boxed and extended bases. |
| `SuperscriptShiftUp` | `S(14)` | `mt2syt.tfm`, direct with selection | Use `sup2` as the common ordinary superscript shift. |
| `SuperscriptShiftUpCramped` | `S(15)` | `mt2syt.tfm`, direct | Use `sup3` for cramped placement. |
| `SuperscriptBottomMin` | `R(X / 4)` | `mt2syt.tfm`, derived | Bound the superscript bottom using the suggested x-height ratio. |
| `SuperscriptBaselineDropMax` | `R(F(18) × r × U)` | `mt2sys.tfm` and `mtpro2.sty`, derived policy | Convert next-style `sup_drop` into the first-level parent em; preserve the source style before rounding. |
| `SubSuperscriptGapMin` | `4 × T` | `mt2exa.tfm`, derived | Use a rule-thickness multiple for separation between simultaneous scripts. |
| `SuperscriptBottomMaxWithSubscript` | `R(4 × X / 5)` | `mt2syt.tfm`, derived | Limit how far the superscript bottom rises before the subscript is moved down. |
| `SpaceAfterScript` | `R(U / 20)` | TeX-based policy | Express the default 0.5 pt script space relative to a reference size of 10 pt. |

The x-height and rule-thickness formulas follow the corresponding [MATH suggestions](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). `SpaceAfterScript` uses the project's `1/20 em`, not the specification's example of `1/24 em`; it also does not preserve a physical 0.5 pt at every size.

Using `sup2` and `sub2` in one common shift does not preserve every TeX branch between `sup1`/`sup2` and `sub1`/`sub2`. The SC comparison retained `sup2`/`sub2`: selecting `sup1` or `sub1` globally improves some branches while changing others. Baseline drops instead use the next-style symbol TFM and its scale relative to the parent. The BD comparison supported this conversion for first-level boxed and extended bases. Nested styles and XeLaTeX scaling retain differences; a font-wide pair cannot encode every TeX style transition.

## 3. Upper and lower limits

| Constant | Current formula | Source / classification | Rationale and qualification |
|---|---|---|---|
| `UpperLimitGapMin` | `E(11)` | `mt2exa.tfm`, policy | Assign `big_op_spacing3` to the upper gap. Retained after the UL comparison across sums, products and integrals; not the direct TeX correspondence. |
| `UpperLimitBaselineRiseMin` | `E(9)` | `mt2exa.tfm`, policy | Assign `big_op_spacing1` to the upper baseline rise; paired with the preceding choice. |
| `LowerLimitGapMin` | `E(10)` | `mt2exa.tfm`, direct | Use `big_op_spacing2` for the lower gap. |
| `LowerLimitBaselineDropMin` | `E(12)` | `mt2exa.tfm`, direct | Use `big_op_spacing4` for the lower baseline drop. |

The upper pair is reversed relative to the traditional TeX correspondence: `big_op_spacing1` supplies the upper clearance and `big_op_spacing3` contributes to the rise constraint. The current formulas are explicitly retained as a compatibility policy in [math_constants.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/math_constants.py). They are not required by OpenType.

The UL comparison tested six upper elements, three operators and two sizes
against Type 1. Swapping the pair improved several sum/product cases but
worsened corresponding integral cases. The original sum and product have TFM
space above the ink that the integral does not. A global swap cannot reproduce
that operator-specific box difference. The current pair was therefore retained,
without claiming that it is closest to Type 1 in every example.

For the tested simple upper elements, PDF measurements fit a reversed-role
minimum-distance model more closely than the model suggested by the field
names. This is an inference about the inspected Word/font path, not a claim
about Word's internal implementation or every Word version. The assignment
already existed in archived Claude-era source; its historical origin and the
later evidence for retention are separate facts.

## 4. Stacks without a fraction rule

| Constant | Current formula | Source / classification | Rationale |
|---|---|---|---|
| `StackTopShiftUp` | `S(10)` | `mt2syt.tfm`, direct | `num3`, for the ordinary rule-free numerator. |
| `StackTopDisplayStyleShiftUp` | `S(8)` | `mt2syt.tfm`, direct | Display numerator parameter `num1`. |
| `StackBottomShiftDown` | `S(12)` | `mt2syt.tfm`, direct | Ordinary denominator parameter `denom2`. |
| `StackBottomDisplayStyleShiftDown` | `S(11)` | `mt2syt.tfm`, direct | Display denominator parameter `denom1`. |
| `StackGapMin` | `3 × T` | `mt2exa.tfm`, derived | Ordinary rule-free separation. |
| `StackDisplayStyleGapMin` | `7 × T` | `mt2exa.tfm`, derived | Larger display separation. |

The gap multiples agree with the [MATH stack suggestions](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). The ordinary upper shift uses `num3`, whereas a ruled fraction uses `num2`.

## 5. Stretch stacks

| Constant | Current formula | Source / classification | Rationale and qualification |
|---|---|---|---|
| `StretchStackTopShiftUp` | `E(9)` | `mt2exa.tfm`, policy | Reuse the current upper-limit rise policy. |
| `StretchStackBottomShiftDown` | `E(12)` | `mt2exa.tfm`, policy | Reuse the lower-limit baseline drop. |
| `StretchStackGapAboveMin` | `E(11)` | `mt2exa.tfm`, policy | Reuse the current upper-limit gap policy. |
| `StretchStackGapBelowMin` | `E(10)` | `mt2exa.tfm`, policy | Reuse the lower-limit gap. |

These are assignments of limit parameters to another use, not dedicated TFM stretch-stack fields. Matching the gaps to limit gaps follows an [OpenType suggestion](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). The SS probes varied the upper shift and upper gap independently in actual Word group-character structures. Both fields affected the intended constraints; the current upper policy was retained. The lower fields served as unchanged controls and were not independently optimized in that experiment. Operator-limit evidence alone is not treated as stretch-stack evidence.

## 6. Fractions

| Constant | Current formula or value | Source / classification | Rationale and qualification |
|---|---|---|---|
| `FractionNumeratorShiftUp` | `S(9)` | `mt2syt.tfm`, direct | Ordinary ruled numerator, `num2`. |
| `FractionNumeratorDisplayStyleShiftUp` | `S(8)` | `mt2syt.tfm`, direct | Display numerator, `num1`. |
| `FractionDenominatorShiftDown` | `S(12)` | `mt2syt.tfm`, direct | Ordinary denominator, `denom2`. |
| `FractionDenominatorDisplayStyleShiftDown` | `S(11)` | `mt2syt.tfm`, direct | Display denominator, `denom1`. |
| `FractionNumeratorGapMin` | `T` | `mt2exa.tfm`, derived | Numerator clearance from the fraction rule. |
| `FractionNumDisplayStyleGapMin` | `3 × T` | `mt2exa.tfm`, derived | Display numerator clearance. |
| `FractionRuleThickness` | `T` | `mt2exa.tfm`, direct | Preserve the default rule thickness. |
| `FractionDenominatorGapMin` | `T` | `mt2exa.tfm`, derived | Denominator clearance from the rule. |
| `FractionDenomDisplayStyleGapMin` | `3 × T` | `mt2exa.tfm`, derived | Display denominator clearance. |
| `SkewedFractionHorizontalGap` | `350` | Fixed; see §9 | Latin Modern Math reference value, also found in STIX Two. Retained after SF tests of actual OMML skewed fractions. |
| `SkewedFractionVerticalGap` | `102` | Fixed; see §9 | Reference ratio applied to the original x-height; not recomputed during a current build. |

The ruled-fraction gap formulas follow the [MATH suggestions](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). The two skewed-fraction constants describe a different structure; a text string such as `a/b` does not test their effect.

The builder translates `FractionNumDisplayStyleGapMin` and `FractionDenomDisplayStyleGapMin` to FontForge's API names `FractionNumeratorDisplayStyleGapMin` and `FractionDenominatorDisplayStyleGapMin`. These are aliases in the interface, not additional constants.

## 7. Overbars and underbars

| Constant | Current formula | Source / classification | Rationale |
|---|---|---|---|
| `OverbarVerticalGap` | `3 × T` | `mt2exa.tfm`, derived | Clearance above the base. |
| `OverbarRuleThickness` | `T` | `mt2exa.tfm`, direct | Original rule thickness. |
| `OverbarExtraAscender` | `T` | `mt2exa.tfm`, derived | Space reserved above the rule. |
| `UnderbarVerticalGap` | `3 × T` | `mt2exa.tfm`, derived | Clearance below the base. |
| `UnderbarRuleThickness` | `T` | `mt2exa.tfm`, direct | Original rule thickness. |
| `UnderbarExtraDescender` | `T` | `mt2exa.tfm`, derived | Space reserved below the rule. |

The multiples follow the [MATH overbar and underbar suggestions](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). These fields control rules drawn by the engine. They are separate from the advance and attachment point of a combining bar glyph.

## 8. Radicals and degrees

| Constant | Current formula or value | Source / classification | Rationale |
|---|---|---|---|
| `RadicalVerticalGap` | `T + T // 4` | `mt2exa.tfm`, derived | Ordinary radical clearance, preserving integer division. |
| `RadicalDisplayStyleVerticalGap` | `T + X // 4` | Both TFMs, derived | Add a quarter x-height in display style. |
| `RadicalRuleThickness` | `T` | `mt2exa.tfm`, direct | Original default rule thickness. |
| `RadicalExtraAscender` | `T` | `mt2exa.tfm`, derived | Space reserved above the radical. |
| `RadicalKernBeforeDegree` | `R(5 × U / 18)` | OpenType suggestion, policy | Space before a radical degree; not a TFM pair kern. |
| `RadicalKernAfterDegree` | `−R(10 × U / 18)` | OpenType suggestion, policy | Negative kern moving the degree toward the radical. |
| `RadicalDegreeBottomRaisePercent` | `60` | OpenType suggestion, fixed percentage | Degree-bottom height relative to radical height. |

These follow the [MATH radical suggestions](https://learn.microsoft.com/en-us/typography/opentype/spec/math#mathconstants-table). The three degree settings have no MTPro2 TFM input in this implementation. They are adopted design recommendations, not uniquely necessary values.

## 9. Fixed values and reference evidence

Archived design records and reference-font inspection identify Latin Modern
Math 1.959, STIX Two Math 2.13 and Cambria Math 6.99 as comparison references.
They explain the current five fixed migration values. The earlier fixed
baseline drops were replaced by the next-style TFM formulas in §2.

Let `X₀` be the original symbol x-height and `C₀` the A height from
`mt2mit.tfm`, both expressed in output units. The Latin Modern ratios below
are normalized to a 1000-unit em. These formulas explain the recorded choice;
the current builder stores the resulting literals and does not load a
reference font or reevaluate these ratios at build time.

| Field | Numerical rationale | Acceptance and limitation |
|---|---|---|
| MathLeading | Latin Modern Math's `154`. | ML tests confirmed an effect on Word automatic spacing. Zero nearly removed separation in stress cases; a large probe added excessive space. Fixed-spacing controls were unchanged. Retain the reference value, without claiming a unique optimum. |
| AccentBaseHeight | `R((450 / 431) × X₀)`, stored as `477`. | AC tests found a glyph-dependent tradeoff: the x-height candidate improved some `f` cases but worsened capital cases. Retain the common raising threshold. |
| FlattenedAccentBaseHeight | `R((664 / 683) × C₀)`, stored as `656`. | No dedicated `flac` substitution exists. Setting this field to zero produced no observed change in the AC corpus. Retention is not a claim of implemented flattening. |
| SkewedFractionHorizontalGap | Latin Modern Math's `350`, also present in STIX Two. | SF probes confirmed independent horizontal spacing effects in actual skewed fractions, including scripts and nesting. Retain the reference spacing. |
| SkewedFractionVerticalGap | `R((96 / 431) × X₀)`, stored as `102`. | SF probes confirmed independent vertical spacing effects. The zero probe reduced projected vertical separation; this alone is not proof of physical collision. |

Reference families are available from [Latin Modern Math](https://ctan.org/pkg/lm-math)
and [STIX Fonts](https://github.com/stipub/stixfonts). The project-specific
adoption decisions are supported by its own records and tests, not endorsed
by those font projects. The ratios recover the numerical rationale; the original document from which every value was first selected is not known.

`AccentBaseHeight` governs raising. Flattening requires a separate account of
available glyph substitutions and engine behavior. Likewise, the SF experiment
used OMML skewed fractions, not a literal `a/b` string. A separate Word linear
fraction control showed contact with the donor's projecting fraction slash;
it was unchanged by the SF probes and is not claimed to be corrected here.

## 10. MinConnectorOverlap

| Field | Current generation rule | Source / classification | Rationale |
|---|---|---|---|
| `MinConnectorOverlap` | Start at `100`; if joining-end measurements `J` exist, use `max(0, min(100, min(J)))`. Otherwise retain the initial value. | Fixed policy plus local outlines | Limit the chosen overlap to the measured connector lengths. |

This field belongs to **MathVariants**, not MathConstants. The reference comparison found STIX Two's `100` and Cambria's approximately `98` after normalization. These support the scale of the initial choice; they do not uniquely determine it.

In `build.py`, `connector_run()` measures how far a nearly constant cross-section extends inward from a joining end, also respecting any part-specific cap. Both endpoints of a repeatable extender are joining edges, even when the part is first or last in the stored recipe. Only a fixed boundary part has its unused outside connector set to zero. The starting value is therefore a migration policy; the limiting operation uses local geometry. The CE correction restored eight previously zero endpoints in vertical arrows, floors and ceilings. The validator now checks adjacency, extender repetition and fixed-part joins across omitted extenders. Fresh Full/Lite OTF/TTF contain 132 valid checked joins per font. LuaLaTeX and XeLaTeX gained the intended overlap; Word already overlapped in A, and retained its reviewed outer extents in B. This is separate from the original curly-brace internal cusp, which was retained after Type 1 comparison.

## 11. Prime compatibility

Primes have no dedicated MathConstant. Their implementation combines source outlines, `ssty`, repeated-prime composition, GSUB, and GPOS. It uses source metrics without being a direct TFM translation.

### Source and vertical transformations

The prime identity comes from `SYT` in [uni_map.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/uni_map.py). Its script design comes from `mt2sys.pfb`, tagged `syt_s` in the builder. Let `G1` denote that design and `V = S(14)`.

| Form | Main transformation | Purpose |
|---|---|---|
| Base prime | Scale `G1` by `r`, move its bottom to `X`, and apply horizontal padding `P`. | Provide a raised, small prime without requiring a superscript structure. |
| `ssty1` | Move the bottom of `G1` to `(X − V) / r`. | Scaling by `r` and raising by `V` then restores the bottom to `X`. |
| `ssty2` | Preserve the native `mt2syf.pfb` slot `0x30` outline and its TFM advance. | Let the engine scale and place the original scriptscript optical design. |

Base and first-script forms are compatibility transformations; the scriptscript form is source-native. The PN review replaced the former compensated copy of `ssty1` with the original scriptscript design. Repeated second-level forward primes use that design at its native advance. In Full, the corresponding backprime preserves `mt2syaf.pfb` slot `0x38` and its TFM advance. Fresh builds and Word/LuaLaTeX/XeLaTeX comparisons accepted this change. The first-level placement equations assume the stated shift; they do not guarantee equality between raw-prime and explicit-superscript input in all nested contexts. A close first-level Word backprime case remains unchanged.

If the script design is absent, the builder instead scales the base by `r` and raises its bottom to `X`. It also applies the size/vertical treatment to the source reversed prime when imported. The repeated-prime and contextual steps below have narrower, explicitly listed coverage.

### Base padding from local geometry

`_extract_prime_padding()` in [source_policy.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/source_policy.py) works in the current 1000-UPM coordinate system:

```text
O = max(0, max(inkRight(g) − TFMWidth(g)))  # mt2mit A–Z and a–z
L = r × inkLeft(prime)                    # mt2sys prime
Q = max(1, R(U / 100))
C = Q
P = ceil(max(0, O + C − L) / Q) × Q
```

`O` uses `mt2mit.pfb` outlines and `mt2mit.tfm` widths; `L` uses `mt2sys.pfb`. Type 1 coordinates are normalized using FontMatrix. Clearance `C` and quantum `Q` are project policy. This is not a copied fixed MTPro2 measurement or simply a TFM italic correction.

### Context classes and repeated primes

[primectx.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/primectx.py) uses the generated font's MATH italic correction:

```text
step = max(1, R(3 × U / 100))
cap = max(step, R(27 × U / 100))
K(g) = max(0, min(cap, R(IC(g) / step) × step))
dx = K(g) − P
```

Eligible preceding glyphs have encoded Unicode characters at or above U+0370 whose category is a letter. A class is omitted when `abs(K(g) − P) < step / 2`. The prime targets are U+2032, U+2033, U+2034, and U+2057. Their outline, advance, and left sidebearing are shifted together by `dx`; contextual `ccmp` selects these copies in the same run.

The class step and cap are a finite approximation, not exact per-glyph correction. Their quality depends on testing collisions, excessive spaces, eligible glyphs, and run boundaries. They are not mathematically determined by Cambria or STIX Two.

Repeated base primes use spacing `R(ssty1 advance × r)`; script forms use their own advances. The builder ligates raw sequences to avoid repeating `P` for each mark and provides a `−P` pair adjustment for shapers that skip the ligature. See the prime-family section of [build.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/build.py).

### What the reference fonts establish

| Reference | Relevant evidence | Limit of the comparison |
|---|---|---|
| Cambria Math | Used during development to compare Word's raw-prime and explicit-superscript appearance. | Its appearance does not prove Type 1 fidelity, and its outlines or internal correction tables were not transplanted. |
| STIX Two Math | Used to investigate Type 1/OpenType differences, native MATH constants, and alternate glyph design. | The record does not establish that its prime algorithm or contextual classes are identical to mtp2otf's. |
| Lete Sans Math v0.50 | Its changelog records resizing primes to align the output of different input forms. | This supports the design objective, not the specific Word padding and contextual algorithm. |

The relevant Lete Sans Math change is **v0.50, dated 2025-08-30**, not the later calligraphic change in v0.60. Its [official changelog](https://github.com/abccsss/LeteSansMath#v050-2025-08-30) identifies U+2032–U+2037 and U+2057 and the goal of consistent output for `f'`, `f\prime`, and `f^{\prime}`. This project found that record after implementing its prime handling; it is corroborating precedent, not the original design source.

The linked [Noto Math guide on primes](https://github.com/notofonts/math/blob/main/documentation/building-math-fonts/index.md#primes) explains why a raised text prime can become too small and high when a math engine treats it as a superscript. Separate base and `ssty` forms are one remedy. That explains the general size-compensation design, while mtp2otf's actual placement still requires its own rendering evidence.

## 12. Other MATH data

| Data | Main source and rule | Implementation |
|---|---|---|
| ItalicsCorrection | TFM `CHARIC` for directly imported source glyphs; derived glyphs follow their transformations. | `build.py`, `audit_source_contract.py` |
| TopAccentAttachment | For source math alphabets, based on `(WD + IC) / 2 + skew kern`; skewchar comes from local declarations. | `source_policy.py`, `build.py` |
| Combining accents | Transform attachments with the outline and advance coordinate system. | `build.py`, `finalize.py` |
| Vertical variants and assemblies | TFM `NEXTLARGER`, `VARCHAR`, and local outlines converted into OpenType constructions. | `build.py`, `finalize.py` |
| Horizontal variants and assemblies | Designed source sizes, macro assembly policy, and constructed connector parts. | `source_policy.py`, `build.py`, `finalize.py` |
| MathKernInfo | The default reflects the package's `nosubscriptcorrection` policy; ordinary GPOS spacing is separate. | `source_policy.py`, `finalize.py` |

The exhaustive enumeration on this page covers the 56 constants and the common overlap, not every glyph-level record.

## 13. Evidence and acceptance scope

The build records the calculation in `math-constants.json`.
[finalize.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/finalize.py)
preserves the script percentages and script space through serialization.
[audit_math_values.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/audit_math_values.py)
checks the serialized OTF values.
[verify_otf_ttf.py](https://github.com/satom-zk/mtp2otf/blob/main/tools/verify_otf_ttf.py)
checks that the OTF and TTF MATH tables compile identically. Under `build/<edition>/`,
`source-policy.json` records source policy, geometry, and input hashes;
`mtpro2-source-contract.json` records source relationships, and
`math-constants.json` records the evaluated values. These are disposable
local snapshots, not public measurement tables. Only validated fonts are
promoted to `out/`; no duplicate evidence bundle is written there.

The final independent audit enumerated all 56 assignments, read the underlying
TFMs directly and checked fresh Full/Lite OTF and TTF. It separately checked
the common overlap and serialized assembly joins. The focused review has the
following scope; its labels identify the retained comparison records.

| Review | Decision | What the evidence establishes |
|---|---|---|
| UL: upper limits | Retain the current pair | A global swap has conflicting sum/product and integral effects; operator-specific TFM box space remains a limitation. |
| BD: baseline drops | Use next-style TFM formulas | First-level parent-em conversion improves the reviewed boxed and extended bases; nested and engine differences remain. |
| ML: math leading | Retain | Word automatic-spacing response demonstrated with fixed-spacing controls. |
| AC: accents | Retain both thresholds | Raising tradeoff measured; no flattening effect observed in the corpus and no dedicated `flac` supplied. |
| SF: skewed fractions | Retain | Separate horizontal and vertical effects demonstrated in actual skewed structures. |
| SS: stretch stacks | Retain | Upper shift and gap independently exercised; lower fields held fixed. |
| SC: common script shifts | Retain `sup2`/`sub2` | Alternatives favor different TeX branches; no common pair restores every branch. |
| PR/PN: primes | Preserve native scriptscript forms | Native Type 1 coordinates and TFM advances verified; Word and fresh Full/Lite TeX regressions passed. |
| CE: connector endpoints | Preserve both extender ends | Eight endpoint corrections only; all other nonvolatile data and control pages preserved. |

The Word PDFs identify Microsoft Word for Microsoft 365, but do not establish
the exact application build. TeX tests use direct `unicode-math`; the returned
Lua tests identify LuaHBTeX 1.18.0. Where XeLaTeX was absent on the build host,
the missing runs were completed using the exact returned fonts elsewhere.
Input/output hashes, test sources, embedded-font checks and measurement scripts
were retained with the review records. These records are distinct from the
repository's concise public specimens.

Source-derived fields and specification-based formulas have reproducible
assignments and regression coverage. They have not all been varied one at a
time. The review supplies a reason for each current assignment and describes
its evidence; it does not assert that every value is uniquely optimal.

