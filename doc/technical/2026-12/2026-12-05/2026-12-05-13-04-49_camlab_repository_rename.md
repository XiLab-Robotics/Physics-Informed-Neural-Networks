# CamLab Repository Rename

## Overview

The former `TwinCAT-TF3820-StandaloneModelTest` GitHub repository was renamed to
[`PINNs-Preliminary-Tests-CamLab`](https://github.com/XiLab-Robotics/PINNs-Preliminary-Tests-CamLab) on 5 December
2026. This is a repository identity and documentation change, not a model
or deployment release.

## Technical Approach

Update the canonical remote URL and documentation references. Retain the
existing submodule path and exact pinned commit so that current checkouts
and model provenance remain reproducible. Historical TwinCAT solution names,
local checkout paths, source hashes and measurement artifacts are unchanged.

## Involved Components

- `.gitmodules`: update only the CamLab URL.
- `reference/codes/TwinCAT_TF3820_StandaloneModelTest`: preserve the
  gitlink at `9c07180b430cf6d156d441b31a091392c505477c`.
- Deployment and technical documentation: update the repository links.

## Implementation Steps

1. Confirm the renamed repository and its canonical branches on GitHub.
2. Replace the former remote URL and repository references without moving
   any submodule or altering its branch or commit.
3. Review the exact Git diff and compare all submodule gitlinks.
4. Use the existing required repository quality check and normal pull
   request workflow. No training, model export, TwinCAT build or machine
   action is involved.
5. Existing checkouts can run `git submodule sync` after updating the
   parent repository. Do not use `git submodule update --remote` merely
   to reflect the rename.
