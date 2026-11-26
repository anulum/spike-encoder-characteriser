<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SPIKE-ENCODER-CHARACTERISER — repository foundation
-->

# Changelog

## [Unreleased]

- Align the development lock and six workflow bootstraps with uv 0.13.4, certifi 2026.10.19 and virtualenv 21.14.9. Keep the existing local Python build distinct from the newer build selected during a fresh bootstrap.

### Security

- The development lock moves virtualenv to 21.14.13, which fixes PYSEC-2026-4402 (GHSA-cx6f-vjhg-g3cc, CVE-2026-115586): its bash activation script could copy an unescaped `--prompt` value into PS1. virtualenv is a transitive development tool only. The dependency receipt records the new wheel, its metadata and the dependency edge that selects it, and every pinned digest follows the changed files. No other package moves.

- Add repository validation tools, dedicated tests, native policy rendering and workflow definitions for qualification.
- Define source-owned encoder, continuous-stimulus and complete-grid boundaries without implementing or qualifying a characterisation runtime.
