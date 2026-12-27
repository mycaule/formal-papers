# formal-papers, reduced to the orthogonal Latin squares

This branch is [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) (Apache-2.0, see `LICENSE`), release v4.36.0 (73c76b4), reduced to the 12 files of the import closure of `PaperLib.Combinatorics.LatinSquare.EulerConjecture`. It is required by [EulerArchivesProofs](https://github.com/Commutator-IO/EulerArchivesProofs) for Euler's thirty-six officers (E530).

The 12 Lean files are unchanged. What differs from the release:

- all other files are removed;
- `lakefile.toml` and `lake-manifest.json` require Mathlib only, since the 12 files import nothing else;
- `lakefile.toml` turns off the `numericProjections` linter, so that the files also build against Mathlib 6c9a0a0.

For anything else, use the original repository.
