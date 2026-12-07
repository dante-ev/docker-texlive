# TikZ-UML

Vendored copy of [TikZ-UML](https://plmlab.math.cnrs.fr/tikzuml/tikzuml) by Nicolas Kielbasiewicz, version 2.0a, distributed under the LaTeX Project Public License 1.3 or later.
TikZ-UML is not on CTAN, so it is not part of TeX Live.
The `Dockerfile` on `main` downloads `tikz-uml.sty` from a commit on this branch, so image builds depend only on GitHub.

`tikz-uml.sty` and `README` are unchanged from upstream tag `v2.0a` (commit `bf0576505dbc71bf4c188f19e67a99386860231e`).
To update, copy both files from a newer upstream tag and update the commit and checksum in the `Dockerfile`.
