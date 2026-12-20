# Launch gap list

Prepared 20 December 2026. Nothing in this note has been applied to GitHub settings, signing, notarization, or store listings.

## Public download page

Current README claims versus verified releases:

| Platform | README before this change | Verified now |
|---|---|---|
| Mac | "distributed through the Apple App Store" | GitHub DMG. Latest Mac tag `macos-1.0.13`, asset `CarriageHL7.dmg`, URL `https://github.com/mr-wilson/CarriageHL7/releases/download/macos-1.0.13/CarriageHL7.dmg`. GitHub `/releases/latest` currently resolves to that same Mac release. |
| Windows | Microsoft Store `https://apps.microsoft.com/detail/9MT80L709S60` | Unchanged. Listing still live. |
| Linux | `linux-x64` tarball | Tag `linux-x64` still holds `carriage-linux-x64.tar.gz`. Release notes say current build is CarriageHL7 1.0.7. Same bytes as tag `linux-1.0.7`. |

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

## Mac notarization, not started

The published DMG is Apple Silicon, ad-hoc signed (`codesign --sign -` in `packaging/macos/pack-dmg.sh`), and not notarized. Remaining steps:

1. Developer ID signing. Replace the ad-hoc identity with a Developer ID Application certificate. Sign the app with hardened runtime and a timestamp, for example:
   `codesign --force --options runtime --timestamp --sign "Developer ID Application: <Name> (<TeamID>)" CarriageHL7.app`
   Then rebuild or re-sign the disk image if the image itself is signed.
2. Notary submission with `notarytool`:
   `xcrun notarytool submit dist/CarriageHL7.dmg --keychain-profile <profile> --wait`
   or the Apple ID / team / app-specific password form of the same command.
3. Stapling:
   `xcrun stapler staple dist/CarriageHL7.dmg`
   and staple the `.app` if it was submitted separately.
   Confirm with `xcrun stapler validate` and `spctl --assess --type execute`.

Do not change signing until asked.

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

- Latest Mac DMG `macos-1.0.13` contains that new icon in `CarriageHL7.icns`.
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
