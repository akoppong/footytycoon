# Football Tycoon

A Godot/C# ownership game foundation. The simulation owns every cash movement, commitment and resolved match; the interface reads immutable reports.

**Implemented milestone:** a playable, offline, three-season ownership milestone. This is the first implementation phase of the supplied architecture, not the complete V1 game or production demo. The original [PRD](docs/PRODUCT_REQUIREMENTS.md) remains the release scope.

## Run

Requires Windows x64, the **.NET 10 SDK**, and **Godot 4.7.2 .NET**. The tools downloaded for this workspace are under the ignored `.tools` directory; a fresh checkout needs those prerequisites installed separately.

```powershell
# Build core, runner, tests and desktop; restore uses NuGet.org.
./scripts/build.ps1 -Desktop

# Launch (automatically uses the local .tools SDK/editor when present).
./scripts/run.ps1

# Or point to your installed .NET edition of Godot.
./scripts/run.ps1 -Godot 'C:/Godot/Godot_v4.7.2-stable_mono_win64_console.exe'

# Nonvisual engine integration probe.
./scripts/run.ps1 -SmokeTest -Headless

# Render all implemented report screens at 100%, 125%, 150%; writes artifacts/screenshots.
./scripts/run.ps1 -SmokeTest

# Export a self-contained Windows build, then smoke-test the exported executable.
./scripts/export.ps1
```

The smoke test creates a separate new career in the local prototype vault on each run. It does not load or overwrite another career. Export requires the official Godot 4.7.2 .NET templates: put `windows_release_x86_64.exe`, `windows_debug_x86_64.exe` and `version.txt` from the [official templates archive](https://godotengine.org/download/archive/4.7.2-stable/) under `.tools/appdata/Godot/export_templates/4.7.2.stable.mono`. They are already present in this workspace.

The current executable is `artifacts/windows-e718398a/FootballTycoon.exe`, including a 1,200-person opening world, weighted academy role intake, fixed retirement announcements, rival replacement offers, free-agent approaches, uncontracted retirement, retained player history, training investment, annual player development, contract decisions, the dated calendar, promotion/relegation, the domestic cup and midseason recruitment. It also includes reviewed fixes for retirement and rival offers at terminal administration boundaries. Rival directors and your sporting director can now seek affordable depth outside transfer windows when below sixteen; owner approaches still require explicit approval. Renewal offers now reassess pay against the next-season division reference while preserving signed terms. It also supports one lower acquisition counteroffer with a saved seller response and separate purchase confirmation; see [acquisition negotiation](docs/ACQUISITION.md). This package uses schema 23 with [compact journal storage](docs/COMPACT_JOURNAL.md), preserving every transaction while reducing checkpoint size. A portable archive is available at `artifacts/FootballTycoon-compact-journal-windows.zip`; extract it before launching. Keep its `.pck`, `data_FootballTycoon.Desktop_windows_x86_64` and `licenses` folders beside it. Earlier packages remain in their original artifact directories. Subsequent export-script runs use a new output directory and report its location. Exported execution was tested on this development PC; a clean-machine acceptance run is still required. See the delivery tracker for validation of this build.

## Play the ownership loop

1. Open **Owner Desk**, inspect Stonebridge FC, and review the £2.8m acquisition. Paying the seller leaves £2.2m personal reserve and £1.4m in the club.
2. Choose one opening plan: preserve cash, pay £650k for hospitality or a first training upgrade, or authorize a £550k forward search with a disclosed wage ceiling. Preview shows cash lows, signed commitments, uncertainty and blocking reasons.
3. Advance by week or to the next monthly review. Staff negotiate the authorized search; the manager selects the team. Recruitment can fail without spending the fee.
4. Inspect **Football** for the cup, table and match moments. During the January window (approvals from the first Saturday of January, with deals complete by 1 February), compare the director’s two forward recommendations or choose to keep the squad. Preview exact terms before authorizing a negotiation. **Business** holds forecasts and reconciliation, **People** the roster, and **History** original mandate terms and outcomes.
5. Save or use **Load / recover**. At the end of June in 2027 and 2028, review the season report and confirm next-season renewals, then choose a fresh capital plan. The close of the 2028/29 season (June 2029) completes this milestone; ownership exits remain deferred. Every screen shows real dates; see [dated calendar](docs/CALENDAR.md).

Tab/Shift+Tab moves focus; Enter activates; Space continues to the next review or opens the required decision; Ctrl+S saves; Escape returns (or leaves final terms open for editing). Continue holds while reviewing a proposal or using settings/recovery. Continue can be remapped in Settings. Text sizes and guidance persist independently of gameplay. This build has no animation or audio.

The interface now follows the supplied Owner Loop / Season Line design: navy-and-ivory workspaces, a selectable decision inbox, a live cash/fixture timeline, proposal comparisons and final terms. Focus the chart and use Left/Right for exact weekly figures and Enter for a played match, or hover with the mouse. See [design update and validation](docs/DESIGN_UPDATE.md) for scope and implementation details.

## Headless runner

```powershell
dotnet run --project src/FootballTycoon.Headless -- PreserveReserve 2026 artifacts/reserve-2026
dotnet run --project src/FootballTycoon.Headless -- Hospitality 2026 artifacts/hospitality-2026
dotnet run --project src/FootballTycoon.Headless -- Recruitment 2026 artifacts/recruitment-2026
dotnet run --project src/FootballTycoon.Headless -- Training 2026 artifacts/training-2026
```

If using this workspace's local SDK, replace `dotnet` with `./.tools/dotnet/dotnet.exe`. The selected strategy applies to season one; subsequent seasons retain cash. Each run uses the same application commands, weekly checkpoints and core as the game and prints a gameplay SHA256 for replay comparisons. It does not represent a validated strategy or guarantee three distinct sporting outcomes.

## Structure

For development-only long-career measurements, see [the isolated endurance runner](docs/ENDURANCE.md). It can probe up to 50 seasons without extending the playable game; reports distinguish completion from population and economy acceptance.

The runner supports a default no-owner-recruitment policy and an opt-in policy that approves affordable director recommendations while below squad cover. [Owner replacement diagnostics](docs/OWNER_REPLACEMENT_DIAGNOSTICS.md) compare them and separate owner/rival shortage weeks. This does not automate owner spending in the playable game.

[Economy cashflow diagnostics](docs/ECONOMY_CASHFLOW.md) reconcile each club's accumulated cash against actual receipts and payments, with separate rolling-year and cumulative reports. They measure the remaining economy balance gap without changing gameplay.

[Rival vacancy diagnostics](docs/RIVAL_VACANCY_DIAGNOSTICS.md) now track weekly recruitment constraints and shortage episodes. Matched gameplay is unchanged; a 104-week episode shows why an all-covered final census alone is insufficient.

[Minimum-squad recruitment](docs/RIVAL_MINIMUM_SQUAD.md) addresses that total-cover gap: rivals below sixteen may seek affordable depth outside windows without requiring an ability upgrade. Working role targets and ordinary financial checks still apply.

| Project | Responsibility |
|---|---|
| `FootballTycoon.Core` | Pure C# world, typed identities, money, content, proposals, forecasts, scheduler, matches, tables |
| `FootballTycoon.Application` | One background writer, immutable queries, transactional candidate publication, save/load coordination |
| `FootballTycoon.Infrastructure` | Local compressed/checksummed snapshot vault and explicit offline platform adapter |
| `FootballTycoon.Desktop` | Godot Control/Container scenes, shared theme, six workspaces |
| `FootballTycoon.Headless` | Reproducible three-season strategy runner |
| `FootballTycoon.Tests` | xUnit invariants, replay, finance, scheduler, persistence and concurrency regressions |

The core solution intentionally excludes the engine project so simulation tools do not require Godot. `scripts/build.ps1 -Desktop` separately builds it. A second traditional `.sln` beside the Godot project is required by the exporter; its project explicitly targets .NET 10 to prevent Godot inserting its default .NET 8 target. There is no backend and no Steam dependency yet.

## CI/CD

Every pull request runs [CI](.github/workflows/build.yml), and `main` accepts changes only through pull requests whose **CI gate** check has passed (repository admins can bypass in an emergency):

| Job | Checks |
|---|---|
| Core | `dotnet format --verify-no-changes`, Release build with warnings as errors, all xUnit tests, NuGet vulnerability audit |
| Desktop | Installs the pinned Godot 4.7.2 .NET editor (SHA-512 verified), format check, Godot build, resource import, headless engine smoke test |
| Headless | Each strategy (PreserveReserve, Hospitality, Recruitment, Training) plays a full three-season career; outcomes and gameplay hashes appear in the run summary |

Run `dotnet format FootballTycoon.slnx` and `dotnet format src/FootballTycoon.Desktop/FootballTycoon.Desktop.csproj` before pushing to satisfy the format check.

[Release build](.github/workflows/release.yml) runs on every push to `main`: it exports the Windows build with `scripts/export.ps1`, smoke-tests the executable, and uploads a zip as a workflow artifact for 30 days. Pushing a version tag (for example `git tag v0.2.0`, then `git push origin v0.2.0`) also publishes that zip as a GitHub Release. Dependabot opens weekly update PRs for GitHub Actions and NuGet packages.

## Saves

The desktop uses Godot's local `user://saves/offline` directory. The run script isolates app data under `.tools/appdata`; when launching the project directly in a normally configured editor, Godot uses its normal application data location. The load screen displays the resolved vault path.

Each immutable `.ftsave` contains bounded metadata, gzip JSON, and a SHA256 over metadata plus payload. Writes flush to a temporary file, reopen and validate, then rename within the vault. The application publishes a changed world only after persistence succeeds. The save browser orders bounded file headers, then fully validates the 20 checkpoints on the displayed page. Older/newer navigation keeps the remaining checkpoints accessible; corrupt files are preserved and omitted from selection. No file pruning is implemented: three logical rotating autosave slot names keep **all** physical snapshots, plus manual, pre-commit recovery and post-commit checkpoints. Disk usage therefore grows. Future retention must preserve branch ancestry and unique recovery points.

Loading any snapshot forks on the next successful write. Duplicate command receipts persist. Unsupported versions are rejected without modifying their source. Current source uses schema 24 and migrates schemas 1–23 in memory without overwriting the original file (schema 6 adds the dated calendar, 7 match detail and availability, 8 contract decisions, 9 annual player development, 10 training investment, 11 player departure records, 12 baseline academy intake, 13 prospective free agents and uncontracted retirement, 14 rival recruitment history, 15 fixed retirement announcements, 16 future academy role weighting without regenerating existing people, 17 future rival offers considering pending competition, 18 new-career population without backfilling existing saves, 19 rival minimum-squad recruitment, 20 owner minimum-squad recommendations, 21 prospective renewal wage basis without rewriting people or signed terms, 22 prospective acquisition counteroffers without changing completed purchases, 23 compact journal rows preserving every transaction, 24 staff mandates starting from the current defaults); the current packaged executable `windows-e718398a` uses schema 23 and predates [staff mandates](docs/OWNER_MANDATE_UI.md). The previous acquisition package `windows-6bff0971` remains at schema 22. The previous renewal-basis package `windows-cc30d158` remains at schema 21. The previous owner-depth package `windows-9af7f414` remains at schema 20. The previous minimum-squad package `windows-70951d7d` remains at schema 19. The previous vacancy-diagnostics package `windows-ed57c0e4` remains at schema 18. The previous recruitment-contention package `windows-8f02f0e0` remains at schema 17. The previous academy-balance package `windows-995b862e` remains at schema 16. The previous performance package `windows-fc5642cf` remains at schema 15. The rival-recruitment package `windows-6cf335a0` remains at schema 14. The free-agent package `windows-77c98849` remains at schema 13. The academy package `windows-a241ab2f` remains at schema 12. The older training package `windows-f618441b` remains at schema 10. Steam Cloud is not implemented.

Players now age and can improve or decline at each season close, before contract recommendations. People shows their development outlook; season reports preserve named before/after results. See [annual player development](docs/PLAYER_DEVELOPMENT.md) for the rules, migration behavior and remaining scope.

Schema-13 source also retains newly released players, offers director-recommended free-agent approaches in People, and records retirement for uncontracted players. See [free-agent rules](docs/FREE_AGENTS.md) for wage timing, windows and remaining lifecycle work.

See [implementation status and remaining gates](docs/IMPLEMENTATION_STATUS.md) for the exact boundary and validation evidence.

See [football calendar and ownership research](docs/FOOTBALL_RESEARCH.md) for the official competition references, deliberate fictional rules, and calendar changes still needed for greater realism.

See [season rollover scope and validation](docs/SEASON_LOOP.md) for annual renewals, save migration and remaining limits.

The current build adds promotion/relegation, tier-based renewal previews, a complete domestic knockout cup and [midseason recruitment](docs/RECRUITMENT_MARKET.md). See [complete-game delivery tracking](docs/DELIVERY_PROGRESS.md) for validation and the remaining full-game scope.

Source also supports [training investment](docs/TRAINING.md): three upgrades, 32-week delivery, additive upkeep and uncertain development benefits based on each player's actual exposure.

Newer source preserves [player departure records](docs/PLAYER_HISTORY.md) when contracts expire, retaining named career history after players leave active squads.

Source also includes [baseline academy intake](docs/ACADEMY.md): up to two young players per club at annual renewal, with disclosed three-year contracts, affordability limits and an owner decline option.

Schema 15 adds [contracted-player retirement](docs/CONTRACT_RETIREMENT.md): announced departures preserve the signed wage term, appear as fixed renewal choices, and leave visible cover shortages when replacements are unavailable.
