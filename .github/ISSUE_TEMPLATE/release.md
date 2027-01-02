---
name: Release checklist
about: Steps to ship an Android build to Google Play.
title: "Release <version> (versionCode <number>)"
labels: ''
assignees: ''

---

Copy this checklist into a new issue for each Google Play release. Delete anything that doesn't apply.

Why it works this way: [decision 0005](https://github.com/The-Forest-Network/the-forest-network-meta/blob/main/Decisions/0005-release-branches.md). For a hotfix, start `hotfix/<version>` from `main` and use it wherever this says `release/<version>`.

## Before the build

- [ ] Every PR for the release is merged into `develop`.
- [ ] Create `release/<version>` from `develop`. From here on, only fixes for this release go on it; don't merge `develop` into it.
- [ ] Open a `release/<version>` → `main` PR with exactly one `PR-` label (e.g. `PR-Misc`). Leave it open until the release is live.
- [ ] On the release branch, bump `VERSION_CODE` and `VERSION_NAME` in `plugins/src/main/kotlin/Versions.kt`. Play Console shows `VERSION_CODE` multiplied by 10, so take the highest number there on any track, divide by 10 and add 1 (50 means enter 6).
- [ ] `tools/manifest/gplay/release/aaptDump.txt` is regenerated to match. It embeds the exact versionCode (multiplied by 10 for the ABI suffix) and versionName, and the "Check manifest has not changed" CI job diffs against it verbatim.
- [ ] Add a changelog file under `fastlane/metadata/android/en-US/changelogs/` if the release needs one (named after the final versionCode).
- [ ] Anything the app links to is live: terms, privacy policy, support page, support email (send a test message).
- [ ] The Play review demo account signs in on a fresh device against production, including any identity-confirmation step. Keep its credentials and recovery key out of chat and issues.

## Build

- [ ] Check out the latest commit of the release branch. `git status` is clean.
- [ ] `local.properties` has the `services.maptiler.*` keys, or maps won't work in the build.
- [ ] In Android Studio: **Build → Generate Signed App Bundle / APK → Android App Bundle**, select the existing upload key (don't create a new one) and the `gplayRelease` variant. Keep the keystore and passwords out of the repo, chat and issues.
- [ ] Confirm the signed bundle has the expected package name, versionCode and versionName.
- [ ] Tag the commit you built from `<version>-<build>`, where `<build>` is `VERSION_CODE` (e.g. `1.2.0-6`), and push only that tag (`git push origin <tag>`, never `--tags`).

## Test the build

- [ ] Upload to an internal testing track in Play Console and wait for processing.
- [ ] Install from the Play Store on a physical device.
- [ ] Sign in and out on a fresh install.
- [ ] Send and receive messages, including in an encrypted room.
- [ ] Safety features Play review expects still work: terms shown before signing in, reporting, blocking, and a reachable contact address.
- [ ] Push notifications, calls and anything else this release touched.
- [ ] Upgrade from the previous production version keeps the session and message history.
- [ ] If the release touches sign-in, registration, token or session handling, or anything depending on MAS, test it against the test-MAS stack first (a build pointed at the test homeserver and auth service, not production): sign in, invite-only registration, password recovery and verification emails, and sign out. Confirm the stack is up and matches production's MAS version and config before relying on it.

## Play Console

- [ ] Promote the tested build to the production track (or a staged rollout). Don't make a new one.
- [ ] "What's new" text is written.
- [ ] Store listing and screenshots meet current requirements.
- [ ] Data safety form, privacy policy URL, content rating and target audience answers are correct.
- [ ] App access instructions include demo credentials and how to reach each feature under review.
- [ ] Countries/regions and any region-specific restrictions are correct.
- [ ] Send for review.

## While in review

- [ ] Demo account and servers (homeserver, auth service) stay up.
- [ ] Watch the support mailbox and the Play Console inbox; reply to reports and Google's questions promptly.
- [ ] If rejected: fix it on the release branch, bump `VERSION_CODE`, re-run this checklist from "Build", and reply in Play Console.

## After approval

- [ ] Roll out to 100% when the staged rollout looks healthy (crash rate, reports).
- [ ] Once it is live, merge the release PR into `main` with a **merge commit** (not squash or rebase). This runs the release workflow; don't upload its bundle.
- [ ] Publish a GitHub Release from the live build's tag: `gh release create <version>-<build> --verify-tag --title "<version>" --generate-notes --latest`. The notes use the `PR-` labels.
- [ ] Merge `main` into `develop`, also with a merge commit.
- [ ] If another release is being tested, merge `main` into its branch too, and upload it again with a higher `VERSION_CODE`.
- [ ] Close this issue.
