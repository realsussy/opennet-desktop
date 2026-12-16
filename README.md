# OpenNet Lite (desktop)

OpenNet Lite is a terminal that only talks to the network, packaged as apps:

- **iPhone and iPad:** an unsigned IPA (see below)
- **Android:** an APK
- **Linux:** an AppImage
- **Windows:** an installer and a portable `.exe`

Lite has no claude.ai features: no chat, no Duo and no sync. Everything else is there: `ping`, `dns`, `trace`, `port`, `netfetch`, the `vpt` package manager, the `omp` program maker with the blocks plugin, arrow-key menus and autofill. Network results are simulated.

## Get the apps built for you (works from a phone)

1. Create a new public repository, for example `opennet-desktop`.
2. Add the files from this folder with the same paths:
   - `package.json`
   - `main.js`
   - `app/index.html`
   - `build/icon.png`
   - `.github/workflows/build.yml`
   - `capacitor.config.json`
   - `assets/icon-only.png`
   - `.gitignore`
3. Open the **Actions** tab, choose **Build apps**, and tap **Run workflow**.
4. After about 5 to 15 minutes, open the finished run and download the files under **Artifacts**. Each one is a zip.

**Easier on a phone:** create a release with a tag that starts with `v`, such as `v1.0.0`. The build runs and attaches the AppImage, the `.exe` files and the APK to that release, so you can download the APK directly with no zip.

## Running the apps

- **iPhone:** the IPA isn't signed, because Apple only lets signed apps run. Install it with a sideloading app such as AltStore, SideStore or Sideloadly, which sign it with your Apple ID. Free Apple IDs expire the app after 7 days and allow 3 apps. TrollStore keeps the app permanently, but only on certain older iOS versions.
- **Android:** open the downloaded `OpenNet-Android.apk`. Android will ask you to allow installing apps from this source, which you need to turn on once. It's signed with a debug key, so Play Protect may show a warning.
- **Linux:** make the file executable and run it.

  ```
  chmod +x OpenNet-*.AppImage
  ./OpenNet-*.AppImage
  ```

  If it doesn't start, install `libfuse2`, or run it with `--no-sandbox`.
- **Windows:** the apps aren't code-signed, so SmartScreen may warn you. Choose "More info", then "Run anyway".

## Build on your own computer

```
npm install
npm start       # run it
npm run dist    # build into the dist folder
```

## Notes

- Add a `LICENSE` file to say how others may use the project.
- OpenNet is independent. It isn't affiliated with KDE, Apple or GitHub.
