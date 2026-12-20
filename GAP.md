# Launch gap list

Prepared 20 December 2026. GitHub topics, description, issues, signing, notarization, and store listings were not changed.

## Public download page

The owner asked to withdraw the Mac DMG and pause Mac builds while CarriageHL7 is prepared for the Apple App Store. The landing page must not claim that the Mac edition is already on the App Store, and it must not link a GitHub DMG.

| Platform | Public download |
|---|---|
| Mac | No GitHub DMG. Planned for the Apple App Store. Not submitted in this pass. |
| Windows | Microsoft Store `https://apps.microsoft.com/detail/9MT80L709S60` |
| Linux | `linux-x64` tarball `carriage-linux-x64.tar.gz`, currently CarriageHL7 1.0.7 |

The current app has no Generate button. First-run copy on the README uses Open or Paste, Listen, Send, and AA.

## Findability, not applied

Current GitHub state for `mr-wilson/CarriageHL7`:

- Topics: none
- Description: `CarriageHL7 sends and listens for HL7 v2 over MLLP.`
- Issues: disabled (`has_issues: false`)

Proposed later, do not apply until asked:

- Topics: `hl7`, `mllp`, `healthcare`, `hl7-v2`, `interface-engine`
- Description: `CarriageHL7 sends, reads, and listens for HL7 v2 over MLLP.`
- Leave issues disabled

## Mac distribution

GitHub DMG builds are paused. The previous DMG path was Apple Silicon, ad-hoc signed, and not notarized. The planned Mac path is the Apple App Store, not a notarized GitHub DMG.

If a GitHub DMG is restored later, notarization would still need Developer ID signing, `notarytool`, and stapling. That work is not the current plan.

## Mac App Store

No existing Mac App Store checklist was found in `mr-wilson/Carriage`, `mr-wilson/CarriageHL7`, landing-repo history, or GitHub issues/PRs. Remaining gaps from the current packaging, without starting a submission:

- Bundle identifier is still `local.carriage.carriagehl7`.
- The DMG path uses ad-hoc signing, not Mac App Store distribution signing.
- `packaging/macos/xcode-build.sh` expects `packaging/macos/CarriageHL7.entitlements`, and that file is not in the private repo.
- No App Sandbox entitlements are present for network client, network server, or user-selected files.
- No App Store Connect listing, screenshots, or privacy answers were prepared in this pass.
- No archive upload or review submission was started.

## Windows Store listing, viewed only

Public page: https://apps.microsoft.com/detail/9MT80L709S60

- Store icon is still the old white outlined rounded square with a letter C.
- Store screenshots still show the older window: no Find, Diff, or Rules; Loopback is present; Listen reply is AE; Listen address is `0.0.0.0`.
- Store description still matches the core send/listen job, and it still omits Find, Diff, Rules, Check, and Redact.
- The listing was not changed.

## Icon status

New icon source: private repo `packaging/macos/icon-source.svg` at commit `bbfb85d` (`feat(macos): build icon from segment SVG`). Dark teal rounded square `#035C55`, three pipe-delimited rows, middle row mint `#93DBB0`, white vertical bars.

- The last published Mac DMG, `macos-1.0.13`, contained that new icon in `CarriageHL7.icns`.
- Windows package assets under `packaging/windows/Assets` (`StoreLogo.png`, `Square150x150Logo.png`, `Square44x44Logo.png`) are still the old C icon.
- Microsoft Store listing still shows the old C icon.
- Landing-page screenshots show the Linux window chrome. They do not show the Windows Store tile.

Packaging was not changed.

## Screenshots and demo

- `images/send.png` and `images/listen.png` were captured from the real Linux build of current `main`, using synthetic sample `01-adt-a01.hl7` (Doe^John, TESTAPP/TESTFAC).
- Those shots show Find, Send, and Listen. Generate is not in the current UI.
- `demo/carriagehl7-send-listen.mp4` is a 58-second recording of that same real app: synthetic ADT A01, PID-5, Listen on `127.0.0.1:2575`, Send, AA.
- The demo was not uploaded anywhere else.

## Unpublished drafts

- `drafts/linkedin.md`
- `drafts/community.md`
- `drafts/search-titles.md`

Do not post these until asked.
