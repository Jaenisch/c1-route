1. Create a free repo on github.com and upload the app/ folder + build.gradle + settings.gradle + gradle.properties.
2. Click Add file -> Create new file -> name it: .github/workflows/build.yml
3. Paste the contents below into .github/workflows/build.yml and commit:

name: Build C1 Route APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.11.1"
      - name: Build Debug APK
        run: gradle assembleDebug --no-daemon
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: c1-route-apk
          path: app/build/outputs/apk/debug/app-debug.apk
