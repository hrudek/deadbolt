# TestFlight from this fork (hrudek/deadbolt)

This fork builds the iOS app with its own Apple team and bundle IDs on GitHub
Actions (`.github/workflows/ios-testflight.yml`). Upstream files stay unchanged:
the workflow rewrites `ios/project.yml` only on the runner.

| | |
|---|---|
| Team | `2ZNGF24932` |
| App / extensions | `dev.rudek.deadbolt`, `.autofill`, `.safari`, `.controls` |
| App Group | `group.dev.rudek.deadbolt` |
| App Store Connect | "Deadbolt Personal" (Apple ID 6848681781), SKU `deadbolt-rudek` |
| Profiles | "Deadbolt AppStore <bundle id>" (App Store, Apple Distribution cert `W74UU6739W`) |

## Start a build

- GitHub → Actions → **iOS TestFlight** → *Run workflow* (branch `testflight`),
  optionally with a marketing version; or
  `gh workflow run ios-testflight.yml -R hrudek/deadbolt --ref testflight`
- or push a tag: `git tag testflight-<anything> && git push fork testflight-<anything>`.

The build number is the workflow run number. After 5–15 minutes of processing
the build appears in TestFlight; the internal group "Deadbolt Internal" gets
every build automatically. Export compliance is answered by
`ITSAppUsesNonExemptEncryption = false` in the app's Info.plist (docs/ios.md).

## Pull upstream changes

```sh
git fetch origin && git switch testflight && git merge origin/dev && git push fork testflight
```

Upstream's own workflows (`ci.yml`, `release.yml`, `deploy-site.yml`) are
disabled in the fork's Actions settings.

## When something changes

- New capability or entitlement upstream: enable it on the App ID, regenerate
  the four profiles (same names) and update the `IOS_PROFILES_ZIP_BASE64`
  secret (a deflated zip; GitHub secrets max out at 48 KB).
- The distribution certificate expires 2027-10-28: renew it, then update
  `IOS_CERTIFICATE_P12_BASE64`/`IOS_CERTIFICATE_PASSWORD` and the profiles.
- Signing material is kept locally in `~/.local/share/ios-build-signing/`.
