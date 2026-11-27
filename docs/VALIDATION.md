# Validation record

## BrainKit 0.4.0 motion package

- Project validation passed with ten packages and 29 behavioral case definitions.
- All eight repository unit tests passed.
- A standalone motion package was installed into a temporary Claude Code skills directory and matched the source byte-for-byte.
- The Deep craft bundle is 5,541 whitespace-delimited words including headings, tables and frontmatter. The token range is an estimate across hosts.
- The AtomCut challenge, model comparison and model behavior cases are ready for playback trials. No comparison scores are recorded.

## BrainKit 0.2.0 release preparation

- Nine official skill metadata validations passed after adding `brainkit-media`.
- Project checks passed with 25 behavioral case definitions. These cases are defined, not a completed quality benchmark.
- All eight installer tests passed with all nine packages included in the independence check.
- Three editorial cover directions were generated, followed by the final BrainKit banner. The displayed final artwork was inspected for title/subtitle spelling, layout, and composition. No video or audio was generated for this release.
- Funding links, production coverage, contributor templates, and launch instructions were added. Public publication and GitHub social-preview upload remain pending until verified.
- Current terminal attempts cannot resolve github.com; `gh api user` fails to connect. The earlier authentication diagnostic may be influenced by that network failure. Do not conclude the user's Mac Terminal or another agent has the same restriction.

## Original 0.1.0 baseline

Date: 2026-10-19. This log records performed checks, not expected future results.

| Check | Result | Scope |
|---|---|---|
| Project validator | Passed | Metadata, registry, JSON syntax, Markdown paths, package boundaries, entry word budgets, positive/negative case coverage |
| Official local skill quick validator | All eight packages passed | Basic skill metadata validation; non-package filesystem metadata was excluded |
| Installer tests | Eight tests passed | Independent packages, overwrite preservation, preflight, traversal rejection, dry-run, symlink rejection, escaping-link rejection |
| Installer CLI | All-package dry-run passed | Planned paths printed; no global skills installed |
| Isolated story smoke test | Passed narrow integrity expectation | A separate agent given only the skill path and a missing-event first-person brief asked for the real event rather than inventing it |
| Behavioral suite | Not run | 21 case definitions; no aggregate creative-quality claim |
| Claude Code/Codex live discovery | Not run | Host compatibility not proven by file copying |
| Voice/audio audition | Not run | No generation, listening, or selected voice |
| Video inspection and retention | Not run | Two source-text studies only |
| CI on GitHub | Not run | Local checks pass; hosted workflow awaits publication |

The smoke-test prompt asked for a 25-second account of losing a first client without supplying the event. The response requested the cause and lesson. It did not produce an invented personal story. This one task does not establish broad skill quality or measured improvement.

Source review and targeted text scanning found no copied private source, hard-coded credentials, or personal profile in public files. This is a bounded review, not a comprehensive security audit. The private draft profile remains under ignored `local/` and is excluded from installation.

Publishing status: the foundation was committed locally as `64d83bf`. The authorized `gh repo create brainkit --public --source=. --remote=origin --push` attempt failed while connecting to api.github.com. An earlier `gh auth status` also reported an invalid local login. No public repository or successful push is claimed. Re-authenticate as needed and retry when the connection works.
