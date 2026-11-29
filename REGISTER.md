# Publishing and registering this project

## Decisions before publication

1. Identify the people who can truthfully be credited in `project.authors` and who accept responsibility in `project.responsible_maintainers`. Both lists must contain human names. Keep the attribution of the discoveries, proofs, implementation and writing to AI systems in the automation narrative. Directing the research or owning an account does not by itself establish authorship of the formalization. If nobody can truthfully occupy the required author field, resolve eligibility with Palomar before attempting submission. ORCID is optional. Approval of its public display is the individual's decision.
2. Confirm that the rights holders authorize distribution of the submitted sources, including the migrated audit proofs. Choose a license accepted by Palomar. Add exactly one root `LICENSE` file containing the complete approved text and set `project.license` to the matching SPDX identifier. The starter's Apache default and Mathlib's license make no decision about the project's own rights. Palomar accepts many standard licenses and uses its pinned detector. Custom terms and Creative Commons NoDerivatives are excluded. [Licensing rules](https://github.com/PalomarRegistry/PalomarPolicy/blob/5bd35cddcfc940532bb5f55e399d68b49b0986a5/CONTRIBUTING.md#25-repository-licence)
3. Approve the metadata, AI account, public repository owner and name, the decision to publish this port, and the relationship you can truthfully declare to the substantive formalization. The investigator reports that the related Hexagon paper is awaiting moderation. A verified version-specific citation can be added when available. This project assigns no Hexagon identifier.

## New repository and immutable revision

After these decisions, extract the source archive into an empty directory. Initialize a new repository there (or use the prepared separate local repository). Put the approved names and license into `formalization.yaml` and add the matching license text. Check the diff, run the local checks in the [README](README.md), and inspect the [evidence](evidence/). Keep build products under the ignored `.lake/` directory. Use the Git identity and GitHub account approved by the responsible people.

For an extracted archive, the following commands prepare the first reviewed commit. Set `PALOMAR_REPOSITORY` to the chosen **new** GitHub `owner/name`. If already using the prepared local Git repository, make the approval changes on its current main branch and commit them.

~~~sh
git init -b main
git add .
git diff --cached --stat
git diff --cached -- formalization.yaml LICENSE
git commit -m "Prepare approved square-packing formalization for Palomar"
git rev-parse HEAD
~~~

After explicit authorization for public release, create an empty public GitHub repository and push this commit. These example commands assume the GitHub CLI is authenticated to the approved account.

~~~sh
gh repo create "$PALOMAR_REPOSITORY" --public --source=. --remote=origin --push
git rev-parse HEAD
git ls-remote origin refs/heads/main
~~~

Compare the two full commit hashes. The local candidate before the metadata approvals is a different snapshot.

## Official predictive preflight

The included [manual workflow](.github/workflows/palomar-preflight.yml) calls the verifier at `351a8fde2398f75215fc3e4ada37061d0ef4f151` with its `palomar-standard-v1` profile and read-only repository permission. Once you have approved the public repository, use **Actions → Palomar mechanical preflight → Run workflow**, choose the branch carrying the final commit and select your truthful authorization relationship. Confirm that the run's SHA equals the intended commit and that the job ran rather than skipped. Download its mechanical report and examine its verdict and kernel results. Subsequent changes produce a new commit and require a new run. Workflow inputs and logs on a public repository are public. The predictive preflight does not create a registry record. [Official workflow instructions](https://github.com/PalomarRegistry/PalomarSubmission/tree/351a8fde2398f75215fc3e4ada37061d0ef4f151)

## Human submission and registration

1. Review the then-current official terms and submission standard. Check that the toolchain and workflow remain supported. Palomar expects an immutable, public GitHub snapshot with up to 500 MiB of source. [How to submit](https://palomar-registry.org/how-to-submit) · [Binding standard](https://github.com/PalomarRegistry/PalomarPolicy/blob/5bd35cddcfc940532bb5f55e399d68b49b0986a5/CONTRIBUTING.md)
2. Open the human submission form. Supply the new `owner/name` and exact 40-character commit SHA, using the root project and default `comparator.json` and `formalization.yaml`. If the interface displays path fields, those are the intended paths. A new entry has no prior Palomar ID. Select the truthful maintainer-or-approval relationship. GitHub sign-in establishes push access. Leave sensitive information out of free-text fields. [Submission host](https://submit.palomar-registry.org/)
3. Keep the private status-page URL. The official mechanical verification run and its inputs are public. The automated editorial review is available from the status page. Address any requested source changes in a fresh commit.
4. After a favorable review, separately decide whether to authorize **Register**. Registration creates a permanent versioned record after the registry database change merges. Keep the version-specific record URL for citation and any later update to the related Hexagon listing. [Registry process and visibility](https://palomar-registry.org/how-to-submit)

No remote publication, hosted preflight, Palomar intake, registration, or legal acceptance formed part of this local preparation.
