<!-- discovery-metadata: cs=0 xaml=15 deps=3 -->
# CMSv2 project context

- Type: Tests project, Windows target, VisualBasic expressions, net10.0, Studio 26.10.1.
- Dependencies: UiPath.System.Activities 26.10.1, UiPath.Testing.Activities 26.10.0, UiPath.UIAutomation.Activities 26.10.8.
- `project.json` `main` names `Main.xaml`, which does not exist (scaffold state). Test cases live only in `designOptions.fileInfoCollection`.

## Layout

- `TestCase.xaml`: the scaffold's blank test case.
- `TestCases/BNCMS_<n>/TC<nn>_*.xaml`: low-code Given-When-Then test cases, one per manual Test Manager test case (BNCMS:159 TC01-TC04, BNCMS:160 TC01-TC04, BNCMS:161 TC01-TC02). Test data are `in_*` arguments whose defaults are working demo values (one HICN per test case, e.g. `TC15901`; providers HH0001/HH0002/HH0101). Records persist in the simulator, so reset its data (or change the HICN) before re-running a case.
- `Workflows/CWF/*.xaml`: one reusable workflow per CWF screen, invoked by the test cases:
  - `PostMspRecord.xaml`: post an MSP record (HICN, MSP type, validity, status, effective date); returns disposition and error codes.
  - `ReadMspHistory.xaml`: read a beneficiary's MSP record history text.
  - `PostHhEpisode.xaml`: post a Home Health PPS episode (provider, start/end, cancellation indicator); returns disposition.
  - `SubmitInstitutionalClaim.xaml`: submit a claim (provider, bill type, revenue code, HCPCS, line date); returns claim status, edit codes, MSN text.

## Conventions and state

- UI targets are captured against the deployed CWF Simulator web app (`https://uipathlabstestcloud.staging.uipath.host/cwf-simulator`) in Object Repository app "CWF Simulator", one screen "CWF Simulator" holding all four tabs' elements. Each `Workflows/CWF` workflow clicks its tab first; cards use `InteractionMode="DebuggerApi"` (Chromium API). The app needs a signed-in UiPath session in Chrome. `validate`/`build` are clean.
- Assertions use Verify Expression / Verify Expression With Operator; Given-section precondition checks use `ContinueOnFailure=False`.
- Dates are typed as `MM/dd/yyyy` strings (InvariantCulture).
- Source of the manual cases: `..\req-reviewer\output\clm104_testcases.json`; requirement source PDF `clm104c27_cwf_ph3_June22-03.pdf`.
