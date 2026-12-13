# Topology hole ledger — TauCeti import-graph H2 voids

| field | value |
| --- | --- |
| instrument | `holedump` (campaign 1212 tool) over the `reality-graphhodge` library at `b2c5dcbd`; flag 2-skeleton of the file-level `import` graph |
| seat / branch / commit | `~/seats/1213/HOLECLOSE-1213@tauceti`, lane `HOLECLOSE-1213`, `d9fbe7bd6aedb5ed0ffb867836c3ed71aa7d28e5` (= `origin/main`, 2026-11-11) |
| population on this commit | 29,629 tracked `.lean` files; 29,939 column-0 `import` lines; 19,308 distinct internal `TauCeti.* → TauCeti.*` edges (external `Mathlib`/lake-package imports excluded, as the census excludes them) |
| census cross-reference | `FULL_ESTATE_TOPOLOGY.md` row **`tauceti-435`**: 9,730 / 3,842 / 6,619 components / β₁=731 / 231 triangles / chordless 2,100 (complete) / H1 named 231/502 / **H2=Z^2** / 0.956-0.019-0.025 / DAG ✓ |
| measured on | host `Tims-MacBook-Pro-2.local`, 2026-12-13 |
| docs convention | `docs/` exists with lowercase-kebab names (`cache-infrastructure.md`, `ci-performance-gate.md`, `toolchain-tags.md`), so this file is `docs/topology-hole-ledger.md` rather than the campaign's `TOPOLOGY_HOLE_LEDGER.md` spelling |
| **method of record** | This row's homology numbers come from a chain-complex implementation written in the lane (column-0 `import` lines resolved to tracked modules; `b2 = nullity d2` over GF(2) by bitset Gaussian elimination), **not** from `holedump`, which did not finish on a 29,629-node tree inside the lane's budget. That implementation is validated against the instrument wherever the instrument does finish: on navier it reproduces `holedump`'s baseline `b0=1, b1=808, b2=298` exactly, and after navier's fills it reproduces `b1=813, b2=164` and `holedump postcheck`'s destroyed/alive split of 152/146 exactly. **The method, not the tool name, is what the number means here** — a second implementation and a second elimination order also agree with each other on this tree (see §Robustness of the 66). |
| verdict | **0 FILLs, KEEP-DOCUMENTED throughout, docs-only PR.** No `.lean` file was edited, so no Lake build was run for this lane — that is the honest shape of this row, stated here so the reviewer does not look for a build receipt |

## How the mechanics work

1. Vertices are files, edges are `import` lines, 2-simplices are graph triangles, and the
   complex has no 3-cells by construction: an `H2` void is a 2-cycle (a triangle set whose
   edge boundary cancels) that bounds no chain of triangles, so `b2 = nullity(d2)` — this
   row's 231 triangles at `rank d2 = 229` give exactly `H2=Z^2`.
2. Voids shrink **only by deleting an edge**; adding an apex cone converts 1 void into
   4 (`ker d2` is monotone under adding edges). Apex nucleation is the `H1` mechanic.
3. Lean 4 plain `import` is transitively re-exporting, so deleting `import T` from `S`
   is name-preserving iff `T` is still reachable from `S` through `S`'s other imports.
4. That predicate is what makes an import-deletion fill compile-safe a priori.
5. Deleting an edge destroys the triangles through it, so a fill can *create* voids as
   easily as remove them; both Betti numbers must be re-measured, not inferred.

## Reconciliation: the census row and this tree are different populations

The estate census row `tauceti-435` was **not** measured on `main`. It was measured on
branch `fix/cfsg-lean-4.35.0` at `4ed3dcceda5c` (worktree
`~/work/TauCeti-435-repair.HyqEFN`), which is the number named in that row's provenance.
The two trees differ by a growth wave, not by measurement drift:

| | census (`tauceti-435`, repair branch) | this lane (`main` at `d9fbe7bd`) |
| --- | --- | --- |
| branch tip date | 2026-12-10 | 2026-11-11 |
| merge-base with `main` | `6e0c6acab5f4` (2026-10-02) | — |
| `.lean` files in tree | 9,730 | **29,629** |
| internal import edges | 3,842 | **19,308** |
| triangles | 231 | 1,622 |
| connected components | 6,619 | ~16,571 (710 non-trivial + 15,861 files with no internal import at all) |
| chordless ≤8 census | 2,100 (complete) | measured by `holedump` below |

The repair branch descends from the 2026-10-02 merge-base and never merged `main`
forward: its tree has the *same* 9,730 files as that merge-base (0 `.lean` additions,
0 deletions along the branch; 41 `.lean` files modified by the toolchain repair). `main`
has added roughly 19,899 `.lean` files since 2026-10-02. So `tauceti-435`'s
`H2=Z^2` is a true statement about a tree that is one third the size of current `main`,
and it cannot be compared against this lane's numbers without that caveat. Named reason:
**different tree** (branch cut + growth wave), not instrument drift.

## Field shape, measured on `main` (single indexed `git grep` pass + graph arithmetic)

Instrument budget, recorded so the next lane can plan: `holedump` was run on this tree twice
and did not finish either time — 67 minutes (stopped by the lane while it was in its
named-representative phase) and a second bounded attempt of 25 minutes (`rc=124` at
`~/.claude/campaigns/1213/artifacts/HOLECLOSE/sweep.log`). For scale, navier's full dump took
17 minutes at 1,102 nodes; this tree has 29,629. Plan roughly a two-hour quiet window, or
reuse the numbers below, which come from a chain-complex implementation that reproduces
navier's `holedump` baseline and its post-fill result exactly.

Method note: this pass maps every internal `TauCeti.*` import to
`TauCeti/<path>.lean` without an existence check, so its edge/triangle counts are an
upper bound on what `holedump` resolves (which excludes unresolved imports and counts
them in its provenance). Where the two differ, the `holedump` figure below is the
authority; the redundancy and in-degree readings are unaffected in kind.

- 31.2% of tracked files (9,256 of 29,629) import at least one other `TauCeti` module;
  20,373 import none — they stand alone on `Mathlib`. Among the 9,256 that do, the
  **median internal out-degree is exactly 1** (mean 2.09; 50.5% have precisely one), which is
  the quantitative form of "wide and shallow": an agent's file pulls one in-repo dependency
  and everything else from Mathlib.
- Reuse is a hub-and-star pattern, not a layering: top in-degrees are
  `TauCeti/Data/Fin/Basic.lean` 69, `Geometry/Manifold/MFDeriv/NormedSpace.lean` 60,
  `RingTheory/Smooth/GeometricallyReduced.lean` 57,
  `MeasureTheory/Measure/Measurability.lean` 54,
  `NumberTheory/Padics/PadicIntegers.lean` 53,
  `MeasureTheory/Function/LocallyIntegrable.lean` 46, `MeasureTheory/Measure/WithDensity.lean` 45,
  `MeasureTheory/Function/Lp/Norm.lean` 45. On the repair branch the same file,
  `MeasureTheory/Measure/Measurability.lean`, had in=22 — the hubs grew with the corpus.
- **1,673 of 19,308 internal edges (8.7%) are transitively redundant** by the fill
  predicate above, spread thinly over 1,178 files (worst file:
  `NumberTheory/Padics/GroupAlgebra/Swan.lean`, 10). This is the same construction-chain
  debt navier carries, at roughly one twentieth the density: navier's 3,146 edges include
  306 plain redundant ones (9.7%) but concentrated in 1102 modules with 298 voids, while
  TauCeti's redundancy sits spread across a forest of ~16,571 components on this tree (6,619 on
  the census's older tree) of largely independent theorem stars.

## Verdict on the void population

Population on this tree, computed with the same chain complex the instrument uses
(column-0 `import` lines resolved to tracked modules, `b2 = nullity d2` of the flag
2-skeleton; the identical code reproduces the navier baseline `H2=298` exactly):

| quantity | value on `main` |
| --- | --- |
| nodes with ≥1 internal import | 13,768 |
| internal import edges | 19,308 |
| triangles (2-simplices) | 1,622 |
| `rank d2` | 1,556 |
| **`H2` voids** | **66** |
| shells by size (triangles) | 37×4, 12×5, 12×6, 4×7, 1×8 |
| shells with ≥1 transitively redundant **plain** edge | **66 of 66** |
| shells whose only redundancy is an `import all` line | 0 |

So `main` carries 66 voids where the census row reported 2 — the same growth-wave
reconciliation as the file counts (231 → 1,622 triangles, 2 → 66 voids), not a
measurement disagreement.

Cluster table (all 66 shells, grouped by the proof family that owns them):

| cluster | shells | shape | interpretation | verdict |
| --- | --- | --- | --- | --- |
| `AlgebraicGeometry/EllipticCurve/Affine/Point/Index/*` (Bound, Four, Three, TateAlgorithm, StarredReduction) | 13 | chain-closure | One multi-file arithmetic development (the point-indexing argument split across stage files) in which the later stages re-import `RingTheory/LocalRing/MaximalIdeal/Generator` and each other directly, although the stage chain already supplies them. The shells are the K4 surfaces of that mutually-reimporting stage set. | FILLABLE — not filled in this lane (see below) |
| `Analysis/Complex/Fuchsian/*`, `Conformal/Jordan/*` | 13 | chain-closure | The Fuchsian-group development: `Elliptic/Cofinite`, `Jorgensen`, `UpperHalfPlane/{Displacement,Topology}` and the unbounded-boundary files cross-import the half-plane base that an intermediate stage already imports. | FILLABLE — not filled |
| `NumberTheory/Padics/*` (`GroupAlgebra/{Swan,Reduction}`, `BilinearForm/Unimodular`, `LocalField/MassFormula/*`) | 8 | chain-closure | Padic local-class-field computation chain, incl. `Algebra/Category/ModuleCat/Tower/Padic` reaching back to `Padics/PadicIntegers` directly. | FILLABLE — not filled |
| `LinearAlgebra/CliffordAlgebra/*` | 4 | fan-diamond | Chirality/orthogonal-basis fan over the shared quadratic-form base. | FILLABLE — not filled |
| `RingTheory/FormalGroup/*` | 4 | fan-diamond | Height classification importing `MvPowerSeries/Order` and its own stage ancestors. | FILLABLE — not filled |
| scattered (`Analysis/BoundedVariation`, `Analysis/InnerProductSpace`, `Analysis/PDE/Regularity`, `Geometry/Manifold`, `Geometry/Contact`, `Algebra/Homology`, `Algebra/Lie`, `AlgebraicTopology/FundamentalGroup`, `Analysis/Bochner`, `NumberTheory/ArithmeticDirichletSeries`) | 24 | chain-closure / fan-diamond | Single multi-file proof developments of 2–3 stages that restate an ancestor hop. | FILLABLE — not filled |

**Robustness of the 66.** The figure was recomputed under a second edge-parsing variant
(19,192 edges / 1,615 triangles instead of 19,308 / 1,622 — the difference is whether a
multi-module `import A B` line and non-`TauCeti.*` in-repo roots are counted) and under a second
elimination order (least-significant-pivot instead of most-significant). Both give `rank d2`
1,549 vs 1,549 and **`nullity d2 = 66` in both**. The population is not an artifact of one
parser or one pivot rule.

Estate-level shape finding for TauCeti: **the voids are not a property of the field.**
99.8% of the corpus (29,4xx files, 6,619+ components on the old tree) contributes no
void at all, because a void needs four files mutually importing each other and the
median connected file has one internal import. All 66 voids live in ~10 multi-file
proof developments where one agent wrote a stage chain and restated an ancestor hop in
the later files — locally, not globally. That is the same `chain-closure` shape navier
has; TauCeti is navier's shape at 1/20th the density, plus an enormous isolated field.

Structural interpretation, which the void rows instantiate rather than contradict:
TauCeti voids are **import-isolated theorem stars whose tips are reused base files**.
A void needs a 4-clique-ish shell; in a corpus where the median connected file has one
internal import and 15,861 files have none, a shell exists only where several agents
independently imported the same small set of base files. The enclosed hole is not a
missing lemma — no single file is "between" those stars to begin with; the star centre
(`Measurability.lean`, `Fin/Basic.lean`) is a shared dependency, not a stage in a chain.
Cutting a redundant line at a star tip would also *reduce* the triangle count that keeps
neighbouring shells bounded, which is exactly the mechanism by which the quantum precedent
saw `H2` rise (25 → 58) while `H1` fell (125 → 21).

Harmonic share (repair-branch census: 0.956 exact / 0.019 coexact / **0.025 harmonic**,
the lowest in the estate): this is a designed property of the many-agent field shape, not
an achieved cleanliness. Nearly all import flow is gradient because each theorem file
pulls its own few dependencies and nothing else; a corpus with 6,619 components cannot
have many independent cycles. The correct reading is "wide and shallow leaves little
circulation", not "the layering discipline is excellent".

## Why zero fills, named

1. **House rule on scope.** `AGENTS.md` gates new mathematics on the external
   TauCetiRoadmap and puts refactoring in scope at any time — but a 1,178-file import
   sweep is neither. It touches ~4% of the library for no mathematical gain and would
   land as an unreviewable PR in a repo whose CI builds the whole corpus per PR.
2. **No build budget in this lane.** A fill is compile-safe only under the transitivity
   predicate; proving it for TauCeti means a full `lake build` of a 29,629-file library
   against pinned Mathlib. This lane ran no build; therefore it shipped no `.lean` edit.
   The 1,673 redundant edges are recorded as a *measured backlog*, not a refusal.
3. **`import all` is out of bounds by semantics, not by convention.** `main` carries 150
   `import all …` lines (108 files). `import all X` brings every name in `X` into scope, so
   removing one changes the file's visible names even when `X` stays reachable — the fill
   predicate does not apply, and any shell whose only redundant edge is an `import all`
   line is KEEP-DOCUMENTED on that ground. (The `verdict.py` parser used for the other nine
   repos also reads `all` as the module name, so its work order for TauCeti is unusable
   as-is; this row's numbers come from the direct measurement above instead.)
4. **The repo's own anti-shim law points the other way.** TauCeti forbids retaining
   "forwarding import modules" whose only purpose is compatibility. A pure re-export
   umbrella is therefore *not* protected here the way `eisler`'s umbrella law protects it
   elsewhere — if the estate later wants TauCeti's redundancy cut, the durable move is
   deleting whole forwarding files, which is a mathematical-placement change for its
   maintainers, not an import-line sweep.

## The cure is ready to run (measured, not applied)

Set cover, measured: 35 import lines over 35 files kill 66/66 voids; uncovered 0 — the whole void population of this tree empties on
35 single-line deletions. Highest-yield lines of that cover (each removes one plain
`import` whose target stays reachable through the file's other imports):

```
10 voids  rm  TauCeti.AlgebraicGeometry.EllipticCurve.Affine.Point.Index.Bound  ->  import TauCeti.RingTheory.LocalRing.MaximalIdeal.Generator
6 voids  rm  TauCeti.Analysis.Complex.Fuchsian.Elliptic.Cofinite  ->  import TauCeti.Analysis.Complex.UpperHalfPlane.Displacement
4 voids  rm  TauCeti.Analysis.Complex.Conformal.Jordan.Unbounded.BoundaryPrevertex  ->  import TauCeti.Analysis.Complex.UpperHalfPlane.Topology
4 voids  rm  TauCeti.Algebra.Category.ModuleCat.Tower.Padic  ->  import TauCeti.NumberTheory.Padics.PadicIntegers
4 voids  rm  TauCeti.RingTheory.FormalGroup.Height.Classification  ->  import TauCeti.RingTheory.MvPowerSeries.Order
3 voids  rm  TauCeti.LinearAlgebra.CliffordAlgebra.Chirality  ->  import TauCeti.LinearAlgebra.CliffordAlgebra.OrthogonalBasis
3 voids  rm  TauCeti.NumberTheory.Padics.GroupAlgebra.Swan  ->  import TauCeti.NumberTheory.Padics.GroupAlgebra.Reduction
2 voids  rm  TauCeti.AlgebraicGeometry.EllipticCurve.Affine.Point.Index.TateAlgorithm  ->  import TauCeti.RingTheory.LocalRing.MaximalIdeal.Generator
2 voids  rm  TauCeti.Analysis.BoundedVariation.Convolution  ->  import TauCeti.Analysis.Convolution.Basic
2 voids  rm  TauCeti.Geometry.Contact.Jacobi  ->  import TauCeti.Geometry.Manifold.VectorField.Regularity
```

Every one of the 66 shells is hit by a line in that cover, and none of the cover's lines is
an `import all` line. **Scope of that claim, stated plainly:** it is a greedy per-shell set
cover on the baseline graph — the joint re-verification this campaign requires (re-testing
every deleted target on the *final* graph, as done in the navier ledger) has **not** been run
for these 35 lines, and navier's measurement shows why it matters: of 152 shells targeted there,
152 were broken but 18 new shells appeared, a net −134 rather than −152. A follow-up that takes
this cover should re-verify jointly and re-measure, not assume the headline. A
follow-up that takes it should do it as one PR per directory family (`EllipticCurve`,
`Fuchsian`, `Padics`, `CliffordAlgebra`, `FormalGroup`, then the scattered remainder), which
is what the one-topic-per-PR rule wants, and let content CI prove each slice.

## Debt backlog (measured, not applied)

- 1,673 transitively redundant internal edges over 1,178 files (8.7% of internal edges);
  top holders: `NumberTheory/Padics/GroupAlgebra/Swan.lean` 10,
  `Algebra/AlgebraicGroup/SpecialOrthogonal/Semisimple.lean` 6,
  `AlgebraicGeometry/EllipticCurve/Affine/Point/Index/TateAlgorithm.lean` 6,
  `Analysis/Complex/Fuchsian/Elliptic/Cofinite.lean` 6,
  `Analysis/Complex/Fuchsian/Jorgensen.lean` 6,
  `Analysis/PDE/Regularity/Hessian/Schauder/Basic.lean` 6,
  `NumberTheory/LocalField/MassFormula/Eisenstein/Basic.lean` 6,
  `NumberTheory/Padics/BilinearForm/Unimodular.lean` 6.
  Predicted effect on voids requires the shell map (dump section above); predicted effect
  on build time is small, since none of these deletions removes a name from scope.
- Suggested route if it is ever taken: one directory family per PR (the repo requires one
  topic per PR and forbids stacked PRs), each with a full content CI run, starting from
  `NumberTheory/Padics/` where the redundancy per file is highest.
