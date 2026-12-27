# formal-papers, reduced to the files three projects import

This branch is [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) (Apache-2.0, see `LICENSE`), release v4.36.0 (73c76b4), reduced to 63 files:

- the 12 files of the import closure of `PaperLib.Combinatorics.LatinSquare.EulerConjecture`, required by [EulerArchivesProofs](https://github.com/Commutator-IO/EulerArchivesProofs) for Euler's thirty-six officers (E530). They are unchanged and import Mathlib only;
- the 50 files of the import closures of `PaperLib.Probability.Malliavin.IsonormalChaos.FourthMoment` and `PaperLib.Probability.PointProcess.ClarkOcone.Representation`, required by [lean-verifications](https://github.com/mycaule/lean-verifications). They import Mathlib and [Tau Ceti](https://github.com/TauCetiProject/TauCeti);
- `PaperLib/NumberTheory/Modular/FreeProduct.lean`, required by [GrothendieckArchivesProofs](https://github.com/Commutator-IO/GrothendieckArchivesProofs) for `PSL(2, ℤ) ≃ ℤ/2 * ℤ/3` (folder 140-4). It is unchanged, imports no other file of PaperLib, and imports Mathlib and Tau Ceti.

What differs from the release:

- all other files are removed;
- `lakefile.toml` and `lake-manifest.json` require Mathlib only. A project that imports the 50 files on probability or `FreeProduct.lean` has to require Tau Ceti itself;
- `lake build` builds the 12 files on Latin squares only;
- `lakefile.toml` turns off the `numericProjections` linter, so that the 12 files also build against Mathlib 6c9a0a0;
- in the 50 files, five lemmas are renamed with a prime, because newer versions of Tau Ceti or [lean-pool](https://github.com/LeanPool/lean-pool) declare them too. Nothing else changes in these files.
  - Tau Ceti: `MeasureTheory.Measure.measurable_restrict'` (in `SpecificEntropy.lean`), `TauCeti.Probability.IsPoissonRandomMeasure.iIndepFun_map_fst_restrict'` and `MeasureTheory.Measure.map_fst_restrict_compProd_eq_withDensity'` (in `MarkedThinning.lean`);
  - lean-pool: `MeasureTheory.Measure.map_restrict_poissonLaw'` and `MeasureTheory.Measure.poissonLaw_congr'` (in `SpecificEntropy.lean`).

For anything else, use the original repository.
