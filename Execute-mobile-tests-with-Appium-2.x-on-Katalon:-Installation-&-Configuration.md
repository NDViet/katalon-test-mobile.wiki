# The reason should use Appium 2.x

The Appium core team does not maintain Appium 1.x anymore since the 1st of January 2022. This means that:
- bugfixes will not be released for Appium 1.x anymore and require you to migrate to Appium 2
- Appium 1 and its packaged drivers are no longer 100% compatible with Android 13/iOS 16 and higher and require Appium 2 to run stably.

Following: https://docs.saucelabs.com/mobile-apps/automated-testing/appium/appium-versions/ 

Appium core team does not maintain Appium 1.x anymore since the 1st of January 2022. All recent versions of officially supported platform drivers are not compatible to Appium 1.x, and require Appium 2 to run.
Katalon Studio added support for Appium 2 from version 9.1.0. If your team is migrating from Appium 1.x to Appium 2.x, read:
- [Migrate Katalon Studio from 8.x to 9.0.0](https://docs.katalon.com/katalon-studio/get-started/workspace-settings/migrate-katalon-studio-from-8.x-to-9.0.0)
- [Migrating from Appium 1.x to 2.x](https://appium.io/docs/en/2.1/guides/migrating-1-to-2/)

In Appium 2.x, one major change is the independence of drivers. This change separates tools and processes of building and using drivers for different platforms. With the ability to install and work with decoupled web drivers based on your application platform (iOS, Android, etc.), you can reduce your setup time and improve mobile testing performance in Katalon Studio.

Following: https://docs.katalon.com/katalon-studio/manage-projects/set-up-projects/mobile-testing/execute-mobile-tests-with-appium-2.x

# Execute Mobile tests with Appium 2.x on Katalon

## Requirements

- KSE (Katalon Studio Enterprise) & KRE (Katalon Runtime Engine) version 9.1.0 onwards.
- [Node.js](https://nodejs.org/en/). Recommend: the latest [Node.js LTS](https://nodejs.org/en/download) (Long-term support) v20.11.1
- [Node Package Manager (NPM)](https://www.npmjs.com/). This is usually bundled with Node.js

## Installation & Configuration

### Node.js and NPM

Following https://nodejs.org/en/download to download and install Node.js and NPM bundled.

Ensure that once installed successfully, via commandline you can see its versions.

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/77d87b45-5772-4b97-beb9-c0d33b9a2260)
