# Sculta / Forma trial

This isolated trial runs the upstream Sculta WebAssembly CLI in GitHub Actions. Sculta was formerly published as Forma; the upstream repository is https://github.com/wrong-nebula/sculta.

## What this trial checks

- Runs the pinned npm release `sculta-3d@0.4.6` on GitHub's Ubuntu runner.
- Evaluates a small parametric flange with strict geometry validation.
- Attempts GLB, OBJ, STL, STEP, and 3MF exports.
- Generates a PNG render and SVG technical drawing.
- Uploads generated files as a downloadable Actions artifact.

## Run it

1. Open the repository's **Actions** tab.
2. Select **Sculta 3D smoke test**.
3. Press **Run workflow** and choose branch `experiment/sculta-lab`.
4. Open the completed run and download artifact `sculta-v0.4.6-smoke-test`.

A push that changes this workflow or files under `sculta-trial/` on the experiment branch also starts the test.

## Important limits

- This is a headless geometry/CLI test, not a Blender-like visual editor and not a browser UI.
- A successful run proves only that the tested operations and exports worked on the GitHub runner.
- The upstream project is GPL-3.0. Review its license before redistributing or integrating its code.
- The test is pinned to the latest upstream release identified for this setup, `v0.4.6`; it does not automatically follow unreleased commits on `main`.
