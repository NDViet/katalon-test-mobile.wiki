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

Ensure that once installed successfully, on the command line you can see its versions.

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/77d87b45-5772-4b97-beb9-c0d33b9a2260)

### Appium

To download and install Appium globally via NPM, on the command line, run the following command

```powershell
npm install -g appium
```

To check what's root directory where packages are installed globally by running the command `npm root -g`

For example, by default Appium is installed globally to `C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium`

In Windows, by default the user profile most be present in directory. In case, you want to install Appium in a dedicated folder. For example, I am using `C:\Softwares\appium` in below commands

```powershell
mkdir "C:\Softwares\appium"
cd "C:\Softwares\appium"
npm install appium
```

With those commands, `appium` is installed to `C:\Softwares\appium` instead of globally.

In the System Environment variables, need to set

```powershell
setx /M APPIUM_HOME "C:\Softwares\appium\node_modules\appium"

setx /M PATH "%PATH%; %APPIUM_HOME%\..\.bin"
```

If you are using `appium` installed globally, just set

```powershell
setx /M APPIUM_HOME "C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium"
```

### Appium drivers

#### Appium UiAutomator2 Driver

The Appium UiAutomator2 Driver for Android native and web apps (via hybrid mode) is based on the Google UiAutomator framework. To learn more about Appium UiAutomator2 Driver, refer to the Appium repository on GitHub: [appium-uiautomator2-driver](https://github.com/appium/appium-uiautomator2-driver).

To install the latest versions of the Appium UiAutomator2 driver, run the following command

```
appium driver install uiautomator2
```

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/e933c6c3-db93-4d24-8dbf-371d576c252a)

Get list drivers installed

```
appium driver list --installed
```

`appium driver list` for the list available support drivers.

### Android Studio

Download and install: https://developer.android.com/studio 

While installing, select to download the needed SDK, emulator, tools, etc.

By default, the SDK will be installed to `C:\Users\%USERNAME%\AppData\Local\Android\Sdk`

However, similar to Appium, we will change the SDK location to a shared directory, for example, `C:\Softwares\android\Sdk`

You can change the SDK directory via `SDK Manager`

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/2f132829-728d-469d-a966-1fa03eb0b61c)

Change the Android SDK Location if needed

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/554bf349-297b-4190-ace0-fe76b45ba2ab)

Based on the SDK location, need to set in the System Environment variables

```powershell
setx /M ANDROID_HOME "C:\Softwares\android\Sdk"

setx /M PATH "%PATH%; %ANDROID_HOME%\build-tools\34.0.0; %ANDROID_HOME%\emulator; %ANDROID_HOME%\platform-tools; %ANDROID_HOME%\tools\bin; %ANDROID_HOME%\tools"
```

### Create emulator

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/a98fb98b-85c1-4663-beb0-950b202f6d8b)

Via Device Manager in Android Studio, create your own emulator with a name.

### Start the emulator

`emulator` is already set in system PATH, hence you can start the emulator via command line as below

```powershell
emulator -avd <your_emulator_name>
```

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/9054578e-e654-4232-be04-203d9eb4d169)

### Katalon Studio

Configure the `Appium Directory` in Window > Katalon Studio Preferences > Katalon > Mobile (By default, the value is getting from env `APPIUM_HOME`)

With `appium` installed globally, the path would be `C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium`

With `appium` installed in a specific folder, for example it would be `C:\Softwares\appium\node_modules\appium`

Now, you are able to run WebUI tests on emulator browser

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/64b8ded2-c76b-4a8c-8134-782f84555118)

Select the emulator that is connecting

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/fd6067fa-62af-446c-97ff-94fa3ae9748b)

Execute the test on the emulator

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/ce5e5554-9e98-454a-97f0-3ee80ed1eafb)

### Katalon Runtime Engine