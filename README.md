# Lambda at NeurIPS 2026: paper board

A static site: the board of twelve NeurIPS 2026 papers (flip cards and answer panels) and one page per paper.
There is no build step and no server code. Any plain file host can serve it as it is.

**Status: internal. All assets created using the Lambda design system are for internal use only.
Do not make this repository or its site public until the design team has approved it for external use,
including the licence for the two Suisse Intl font files in `fonts/`.**

## Layout

- `index.html`: the board. A card flips on hover (first tap on a touch screen); selecting it opens the answer panel. `#rise` style links open a panel directly.
- `<paper>/index.html`: the one-pager for each paper (`agentodyssey`, `adaptive`, `dci`, `rise`, `tts`, `openjarvis`, `anyhand`, `omni`, `campus`, `causal`, `overlay`, `spin`).
- `fonts/`, `img/`: shared files. A paper's own pictures sit in `<paper>/img/`.
- `.nojekyll`: tells GitHub Pages to serve the files untouched.

All links between pages are relative, so the site works at any address and under any sub-path.

## Publishing on GitHub Pages

Per Lambda policy, host only under a Lambda-owned GitHub organization
(`lambdal`, `lambdal-support`, `lambdal-testing`, `LambdaLabs` or `LambdaLabsML`).

1. Create a repository in one of those organizations, for example `LambdaLabsML/neurips-2026`.
2. Commit the contents of this folder at the repository root and push to `main`.
3. In the repository: Settings, Pages, "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<organization>.github.io/<repository>/`.

## Changing the content

These pages are generated. Change the source and regenerate the folder; do not hand-edit the HTML here.
