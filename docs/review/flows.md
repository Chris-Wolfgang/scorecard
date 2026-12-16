# Review flow map — scorecard

The thorough code review (`claude-sessions/standards/code-review.md`) uses this map. A **file pass** reads every file. A **flow pass** traces each flow below end to end, through every file it crosses, and checks the invariants listed against it. When a reviewer finds a flow that is missing, they add it here in the ledger PR.

This repository is a fork of OpenSSF Scorecard (Go module `github.com/ossf/scorecard/v5`). The map covers the `main` branch. Test data, generated mocks, the generated policy protobuf and `go.sum` are one catch-all area, matched first, so the code areas hold only hand-written code.

## Areas

A file belongs to the first area whose pattern it matches.

| # | Area | Paths | Files | Lines (approx.) |
|---|---|---|---|---|
| 1 | generated-testdata | every `testdata/` directory, `clients/mockclients/`, `*_mockclient.go`, `policy/policy.pb.go`, `go.sum` | 358 | 13.5k |
| 2 | checks-raw-pinning | `checks/raw/pinned_dependencies*`, `checks/raw/shell_download_validate*`, `checks/fileparser/` | 10 | 8.7k |
| 3 | checks-raw | the rest of `checks/raw/` (including `checks/raw/github/`, `checks/raw/gitlab/`) | 36 | 8.7k |
| 4 | checks-scoring | the rest of `checks/` (`checks/*.go`, `checks/evaluation/`), `docs/checks/` (`checks.yaml` and its reader, generator and validator) | 91 | 14.7k |
| 5 | probes-a-h | `probes/` directories starting `a`-`h` (`archived` … `hasUnverifiedBinaryArtifacts`) | 80 | 8.2k |
| 6 | probes-i-z | the rest of `probes/` (`internal/`, `utils/`, `zrunner/`, `entries.go`, `issueActivityByProjectMember` … `webhooksUseSecrets`) | 81 | 10.6k |
| 7 | clients-github | `clients/githubrepo/`, `clients/git/`, `clients/localdir/`, `clients/ossfuzz/`, root `clients/*.go` (interfaces, OSV, CII) | 85 | 11.5k |
| 8 | clients-gitlab-azdo | `clients/gitlabrepo/`, `clients/azuredevopsrepo/` | 90 | 12.4k |
| 9 | core | `pkg/` (`pkg/scorecard`: `Run`, result formats, JSON schemas), `checker/`, `finding/`, `errors/`, `log/`, `remediation/`, `stats/` | 51 | 13.3k |
| 10 | cli | `cmd/` (root, `serve`, `mcp`, conformance, package managers, `cmd/internal/*` including `scdiff`), `options/`, `policy/`, `config/`, `cron/`, `main.go` | 57 | 10.5k |
| 11 | internal-e2e | `internal/` (probe registry, `checknames`, `checkdef`, `conformance`, `ghworkflow`, `dotnet`, `packageclient` (deps.dev), `redirectguard`, …), `e2e/`, `tools/`, `utests/` | 71 | 11.3k |
| 12 | openspec | `openspec/` (specs and change proposals) | 71 | 11.0k |
| 13 | docs-governance | the rest of `docs/`, `governance/`, `artwork/`, root `*.md`, `CHARTER.pdf`, `LICENSE` | 47 | 11.6k |
| 14 | ci-build | `.github/`, `scripts/`, root dotfiles (`.golangci.yml`, `.goreleaser.yml`, `.ko.yaml`, `.codecov.yml`, …), `Makefile`, `Dockerfile`, `go.mod`, `codeql.js`, `lychee.toml`, `security-insights.yml` | 40 | 3.2k |

## Invariants

| Id | Name | Meaning |
|---|---|---|
| I1 | score-correct | Each check's score follows `checks.yaml` and the evaluation code exactly: proportional and weighted scores (`CreateProportionalScore*`, `AggregateScores*`) stay in 0-10, `GetAggregateScore` weights by risk, and the reason text matches the score. |
| I2 | inconclusive-not-pass | Missing data, an API error or an unsupported platform yields `CreateInconclusiveResult` / `CreateRuntimeErrorResult` (score -1) or an `OutcomeError` finding, never a passing score or a silent zero. |
| I3 | raw-probe-separation | Raw collectors (`checks/raw`) only gather `checker.RawResults`; probes turn raw data into `finding.Finding`s with one `Outcome` each; evaluation only scores findings. Every probe's required raw data is registered (`internal/probes.MustRegister`). |
| I4 | platform-parity | GitHub, GitLab, Azure DevOps and local-directory clients implement `clients.RepoClient` with the same semantics; a method a platform cannot support returns `clients.ErrUnsupportedFeature` and the check degrades to inconclusive, not to a wrong score. |
| I5 | parse-robustness | Workflow, Dockerfile, shell, csproj and other file parsing (`fileparser`, `shell_download_validate`, `ghworkflow`, `internal/dotnet`) never panics on hostile or malformed input; script-injection and pinning detection have no easy false negatives. |
| I6 | output-schema | `AsJSON` / `AsJSON2`, `AsRawJSON`, `AsSARIF`, `AsProbe`, `AsInToto` and `AsString` match the published schemas (`json.v2.schema`, `json.raw.schema`) and stay backward compatible; details obey the log level and `showDetails`. |
| I7 | network-safety | Outbound HTTP uses the configured transports, respects rate limits and token handling, follows redirects only within `redirectguard` rules, and never logs tokens. |
| I8 | policy-and-config | `--policy` (`policy.ParseFromFile` / `GetEnabled`) and the maintainer annotation file (`config.Parse`) validate their input and only select or annotate checks; they never change a score silently. |
| I9 | determinism | The same commit and options give the same results: no map-order or time-of-day dependence in findings, scores or output order. |
| I10 | fail-closed | CI, release and image-publishing gates fail when they cannot evaluate; releases are reproducible and signed as `goreleaser.yaml` / `publishimage.yml` describe. |

## Flows

| Id | Flow | Path | Invariants |
|---|---|---|---|
| F1 | CLI run | `main.go` → `cmd/root.go` (`scorecard --repo/--local/--npm/--pypi/--rubygems/--nuget`) → `options.Options` validation (file mode `git` / `archive`) → client selection → `scorecard.Run` → format and write | I4 I6 I8 I9 |
| F2 | Library run | `scorecard.Run(ctx, repo, opts...)` (`WithChecks`, `WithProbes`, `WithRepoClient`, `WithCommitSHA`, `WithCommitDepth`, `WithFileModeGit`, …) → `runScorecard` → `runEnabledChecks` / `runEnabledProbes` → `Result` | I2 I3 I9 |
| F3 | Check execution | `checks.GetAll` / `GetAllWithExperimental` → `checker.NewRunner` → `Runner.Run(ctx, check)` → `checks/<check>.go` → `checks/raw/<check>` → probes → `checks/evaluation/<check>` → `checker.CheckResult` | I1 I2 I3 |
| F4 | Probe execution | `internal/probes.MustRegister` / `MustRegisterIndependent` / `Get` → `probes/entries.go` → `probes/zrunner.Run(raw, probes)` → each `probes/<name>/impl.go` `Run(raw)` → `[]finding.Finding` → `AsProbe` | I3 I2 I9 |
| F5 | Pinning and dangerous workflows | `checks/raw/pinned_dependencies` + `shell_download_validate` + `checks/fileparser` + `internal/ghworkflow` → `pinsDependencies`, `hasDangerousWorkflowScriptInjection`, `hasDangerousWorkflowUntrustedCheckout`, permission probes → `checks/evaluation/pinned_dependencies` / `dangerous_workflow` / `permissions` | I5 I1 I3 |
| F6 | Repository clients | `clients.RepoClient` → `githubrepo.NewRepoClient` / `CreateGithubRepoClient` (GraphQL + REST, `GetOrgRepoClient`), `gitlabrepo`, `azuredevopsrepo`, `localdir`, `clients/git` (file mode git) → tarball / file listing / commits / branches / releases / workflows | I4 I7 I2 |
| F7 | External data clients | OSV vulnerabilities, OpenSSF Best Practices (`DefaultCIIBestPracticesClient`), `ossfuzz.CreateOSSFuzzClient`, deps.dev package client (`internal/packageclient`), `cmd/package_managers.go` npm / PyPI / RubyGems / `cmd/internal/nuget` → repository URL | I7 I2 |
| F8 | Results and formats | `Result` → `GetAggregateScore` / `FormatResults` → `AsString`, `AsJSON`, `AsJSON2`, `AsRawJSON`, `AsSARIF`, `AsProbe`, `AsInToto`; `ExperimentalFromJSON2` reads results back; `docs/checks` supplies risk, docs and remediation | I6 I1 I9 |
| F9 | Policy and maintainer annotations | `policy.ParseFromFile` → `GetEnabled` (checks and modes) → SARIF; `config.Parse` (`scorecard.yml`) → `CheckResult.Annotations` | I8 I6 |
| F10 | Server modes | `cmd/serve.go` (`serve`, HTTP API) and `cmd/mcp.go` (`mcp`, `cmd/internal/mcp` server / catalog / provider) → `scorecard.Run` → JSON | I7 I6 I2 |
| F11 | Conformance and scdiff | `runConformance` → `internal/conformance.Evaluate` / `DefaultBranchFinding` → `conformanceReport` / `writeConformance`; `cmd/internal/scdiff` `generate` / `compare` over `repositories.txt` (run by `scdiff.yml`) | I1 I9 |
| F12 | Release and CI gates | `Makefile` / `.golangci.yml` → `main.yml`, `lint.yml`, `verify.yml`, `integration.yml` (with `e2e/`), `gitlab.yml`, `codeql-analysis.yml`, `depsreview.yml`, `links.yml`, `osps-baseline*.yml`, `scorecard-analysis.yml` → `goreleaser.yaml` (`.goreleaser.yml`) / `docker.yml` / `publishimage.yml` (`.ko.yaml`, `Dockerfile`) | I10 |
