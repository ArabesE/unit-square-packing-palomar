# Palomar submission fields

| Form field | Value |
| --- | --- |
| GitHub repository | `ArabesE/unit-square-packing-palomar` |
| Commit | The full 40-character SHA of the tested release. In that checkout, run `git rev-parse HEAD` and compare it with the preflight run's head SHA. |
| Project path | Leave blank for the repository root. |
| Comparator configuration | `comparator.json` (default) |
| Formalization metadata | `formalization.yaml` (default) |
| Authorization relationship for Huilong Bian | I am a responsible author or maintainer |

Huilong Bian maintains the substantive formalization in this repository. If a delegate runs the predictive preflight with Bian's approval, the delegate's relationship is “I have approval from a responsible author or maintainer.” The Hexagon manuscript is awaiting moderation. The source reference is the public manuscript at its immutable Git revision. [Metadata](formalization.yaml) · [Palomar submission guide](https://palomar-registry.org/how-to-submit)

## Reproduce the hosted preflight

Making the repository public triggers a preflight under the maintainer’s authorization to the release agent. To repeat it manually, under **Actions → Palomar mechanical preflight → Run workflow**, select the branch whose head matches the desired SHA and the relationship that applies to the person requesting the check. Confirm the run's commit and inspect its preparation, verification and result artifacts. The workflow calls the official verifier pinned to `351a8fde2398f75215fc3e4ada37061d0ef4f151` in full predictive mode with read-only repository access. Registry intake and its legal declarations are separate steps for the submitter. [Workflow](.github/workflows/palomar-preflight.yml) · [Preflight history](https://github.com/ArabesE/unit-square-packing-palomar/actions/workflows/palomar-preflight.yml)
