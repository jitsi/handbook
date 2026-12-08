---
id: releases
title: Releases
---

:::tip
Release notes for Jitsi Meet are kept [here](https://github.com/jitsi/jitsi-meet-release-notes).
:::

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs queryString="release">
  <TabItem value="mobile" label="Mobile" default>
### Apps

| Android | Android (F-Droid) | iOS |
|:-:|:-:|:-:|
| [<img src="https://raw.githubusercontent.com/jitsi/handbook/master/docs/assets/google-play-badge.png" height="50" />](https://play.google.com/store/apps/details?id=org.jitsi.meet) | [<img src="https://raw.githubusercontent.com/jitsi/handbook/master/docs/assets/f-droid-badge.png" height="50" />](https://f-droid.org/en/packages/org.jitsi.meet/) | [<img src="https://raw.githubusercontent.com/jitsi/handbook/master/docs/assets/appstore-badge.png" height="50" />](https://itunes.apple.com/us/app/jitsi-meet/id1165103905) |

### Apps (beta)

If you are feeling adventurous and want to get an early scoop of the features as they are being
developed you can also sign up for our open beta testing here:

| Android | iOS |
|:-:|:-:|
| [Play Store Beta](https://play.google.com/apps/testing/org.jitsi.meet) | [TestFlight](https://testflight.apple.com/join/isy6ja7S)

### SDKs

| Android | iOS |
| :--: | :--: |
| [Maven repository](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-android-sdk#use-pre-build-sdk-artifactsbinaries) | [GitHub releases](https://github.com/jitsi/jitsi-meet-ios-sdk-releases) (Swift Package Manager or CocoaPods, see the [iOS SDK guide](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-ios-sdk#usage))
  </TabItem>
  <TabItem value="desktop" label="Desktop">
| Windows | macOS | GNU/Linux (AppImage) | GNU/Linux (Deb) |
| :--: | :--: | :--: | :--: |
| [Download](https://github.com/jitsi/jitsi-meet-electron/releases/latest/download/jitsi-meet.exe) | [Download](https://github.com/jitsi/jitsi-meet-electron/releases/latest/download/jitsi-meet.dmg) | [Download](https://github.com/jitsi/jitsi-meet-electron/releases/latest/download/jitsi-meet-x86_64.AppImage) | [Download](https://github.com/jitsi/jitsi-meet-electron/releases/latest/download/jitsi-meet-amd64.deb) |

The desktop applications are based on Electron. For macOS, it is also available as a `brew` cask which can be installed using `brew install jitsi-meet`.
  </TabItem>
  <TabItem value="server" label="Server">
### Docker images

See the Docker image releases [here](https://github.com/jitsi/docker-jitsi-meet/releases).

### Debian/Ubuntu packages

* [`stable`](https://download.jitsi.org/stable/) ([instructions](https://jitsi.org/downloads/ubuntu-debian-installations-instructions/))
* [`testing`](https://download.jitsi.org/testing/) ([instructions](https://jitsi.org/downloads/ubuntu-debian-installations-instructions-for-testing/))
* [`nightly`](https://download.jitsi.org/unstable/) ([instructions](https://jitsi.org/downloads/ubuntu-debian-installations-instructions-nightly/))

### Web frontend

Latest stable release | [![release](https://img.shields.io/badge/release-latest-green.svg)](https://github.com/jitsi/jitsi-meet/releases/latest) |
|---|---|

Prebuilt [source builds](https://download.jitsi.org/jitsi-meet/src/) are also available.

:::note
Generally, you won't need to download this, as it's part of the Debian packages and Docker images already.
:::
  </TabItem>
</Tabs>
