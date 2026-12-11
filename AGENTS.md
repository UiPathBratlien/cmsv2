# UiPath Project: CMSv2

Type: Tests · Target: Windows · Expressions: VisualBasic · Studio: 26.10.1

## Working here

- Load the `uipath-rpa` skill for anything touching a workflow file. For other `uip` areas use the
  matching skill, or `uip <cmd> --help` — not this file.
- `.xaml`, `.cs` and `project.json` are strict-schema files Studio must be able to reopen. Edit them
  through the skill's conventions, leave the Studio-generated view-state blocks alone, and run
  `uip rpa validate` after every change.
- Done means `uip rpa validate` comes back clean and `uip rpa build` succeeds. A change is not
  finished until both do.
- `uip rpa run` executes on this machine and may drive the desktop UI. Confirm with the user first.
- Only `uip rpa publish` when explicitly asked — it pushes a version to a shared Orchestrator tenant.

## Layout

- `Main.xaml` — entry point
- `project.json` — manifest: dependencies, entry point, expression language, target framework.
  Ground truth; prefer it over the header above, which is a snapshot from creation time.
- `.objects/`, `.screenshots/` — Object Repository source. Commit these.
- `.settings/` — project settings. Commit these.
- `.local/` — generated. Don't edit or commit.

## When something is missing

- **`uip` not found** — ask the user to install it; it needs admin rights and installs runtimes, so
  don't run it yourself. A new shell is needed afterwards before `uip` is on PATH.
  `curl -fsSL https://download.uipath.com/uipath-cli/install.sh | bash` (macOS/Linux) or
  `irm https://download.uipath.com/uipath-cli/install.ps1 | iex` (Windows).
  Install trouble behind a corporate proxy is usually `@uipath` npm scope configuration:
  <https://docs.uipath.com/coding-agents/standalone/latest/user-guide/install-and-set-up>
- **No UiPath skills in your skill list** — run `uip skills install`, then restart the agent session.
  Skills installed mid-session are not loaded into the one already running.
- **Auth error** on anything touching Orchestrator, Studio Web, Integration Service or publishing —
  ask the user to run `uip login`. It opens a browser, so you can't complete it yourself.
  Non-interactive alternative: `uip login --client-id <id> --client-secret <secret>`.
- **No user to ask** (headless or CI) — stop and report the blocker. Don't install, publish, or guess.

<!-- PROJECT-CONTEXT:START -->
<!-- discovery-metadata: cs=0 xaml=15 deps=3 -->
## Project context

- `TestCases/BNCMS_<n>/TC<nn>_*.xaml`: Given-When-Then test cases for BNCMS:159 (TC01-TC04), BNCMS:160 (TC01-TC04) and BNCMS:161 (TC01-TC02), registered in `project.json` `fileInfoCollection`. Test data are `in_*` arguments whose defaults are working demo values (one HICN per test case, e.g. `TC15901`); records persist in the simulator, so reset its data before re-running.
- `Workflows/CWF/`: one reusable workflow per CWF screen (PostMspRecord, ReadMspHistory, PostHhEpisode, SubmitInstitutionalClaim), invoked by the test cases.
- UI targets point at the deployed CWF Simulator (`https://uipathlabstestcloud.staging.uipath.host/cwf-simulator`, Chrome, sign-in required) through Object Repository app "CWF Simulator" (one screen, all four tabs). Each screen workflow first clicks its tab. Cards use `InteractionMode="DebuggerApi"`. `validate`/`build` are clean.
- `main` in `project.json` names `Main.xaml`, which does not exist (scaffold state).
<!-- PROJECT-CONTEXT:END -->
