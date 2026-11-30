# Reel Panda

A panda that floats over Instagram and YouTube, counts reels, grows, and flies when your daily time limit is reached.

## Build the APK (free, on GitHub)
1. Create a new GitHub repository.
2. "Add file" > "Upload files": drag in the `app` folder, `build.gradle`, `settings.gradle`, `README.md`, `prompts.md`. Commit.
3. "Add file" > "Create new file". Name it `.github/workflows/build.yml`, paste in the contents of that file, commit.
4. Open the "Actions" tab and wait for "Build APK" to get a green tick.
5. Open that run and download `ReelPanda-apk` (a zip containing `app-debug.apk`).

## Install on your phone
1. Send the APK to your phone, open it, and allow installing from that source.
2. Open Reel Panda > "Open Accessibility settings" > turn on Reel Panda.
3. If it says "Restricted setting": Settings > Apps > Reel Panda > three dots > "Allow restricted settings", then repeat step 2.

Menu names differ a little between phones.

Note: each GitHub build is signed with a new debug key. To install a newer build, uninstall the old one first (this clears saved counts).

## Test checklist
- [ ] Installs on a real Android phone
- [ ] Panda stays on top of Instagram and YouTube
- [ ] Panda flies at the time limit (set it to 1 min to test)
- [ ] Count survives a phone restart
- [ ] Level 2: over 20 reels, count is within 2 of yours (test both apps)
- [ ] Works with no internet permission and no login

## Notes
- Time counts all use of Instagram and YouTube, not only reels.
- Automatic counting relies on screen element names inside those apps, which can change.
