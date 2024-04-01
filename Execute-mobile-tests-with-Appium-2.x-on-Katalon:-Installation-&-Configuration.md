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
- [Node.js](https://nodejs.org/en/). Recommend: the latest [Node.js LTS](https://nodejs.org/en/download) (Long-term support)
- [Node Package Manager (NPM)](https://www.npmjs.com/). This is usually bundled with Node.js

## Systems

The procedures tested on
- OS: Windows 10, 11
- Command-line shell: Windows PowerShell
- Nodejs: v20.11.1+
- NPM: v10.2.4+
- JDK: 17+
- Android Studio: v2023.2.1+
- Appium: v2.5.1+
- Katalon: v9.3.2+
- UiAutomator2 driver: v3.0.4+
- Chrome driver: v113+

## References

Chrome drivers download
- v114 backwards: https://chromedriver.storage.googleapis.com/index.html
- v115 onwards: https://googlechromelabs.github.io/chrome-for-testing/

Appium:
- UiAutomator2: https://github.com/appium/appium-uiautomator2-driver
- Inspector: https://github.com/appium/appium-inspector
- Ecosystem: https://appium.io/docs/en/latest/ecosystem/

Android Studio:
- https://developer.android.com/studio
- SDK Tools: https://developer.android.com/tools

## Installation & Configuration

### Node.js and NPM

Following https://nodejs.org/en/download to download and install Node.js and NPM bundled.

Ensure that once installed successfully, you can see its versions on the command line.

### Appium

To download and install Appium globally via NPM, on the command line, run the following command

```powershell
npm install -g appium
```

To check what's root directory where packages are installed globally by running the command `npm root -g`

For example, by default Appium is installed globally to `C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium`

Now, we set up a shared directory with Appium so other users can use it. This also makes the tools independent of particular user profiles.

```powershell
mkdir "D:\MobileTesting\appium"
cd "D:\MobileTesting\appium"
npm install appium
```

With those commands, `appium` is installed to `D:\MobileTesting\appium`.

In the System Environment, `APPIUM_HOME` variables need to be set

```powershell
Powershell -Command 'setx -m APPIUM_HOME \"D:\MobileTesting\appium\node_modules\appium\"'
```

Notes:
- `setx -m` requires `Run as Administrator`
- Anytime you set a new system environment, you need to open a new command-line shell to take a new env update.

### Appium drivers

#### Appium UiAutomator2 Driver

The Appium UiAutomator2 Driver for Android native and web apps (via hybrid mode) is based on the Google UiAutomator framework. To learn more about Appium UiAutomator2 Driver, refer to the Appium repository on GitHub: [appium-uiautomator2-driver](https://github.com/appium/appium-uiautomator2-driver).

To install the latest versions of the Appium UiAutomator2 driver to the `APPIUM_HOME`, run the following command

```powershell
cd $env:APPIUM_HOME\..\.bin
.\appium driver install uiautomator2
```

> D:\MobileTesting\appium\node_modules\\.bin

**Note**: If you get an error while installing, let's follow the instructions to set a system environment `APPIUM_SKIP_CHROMEDRIVER_INSTALL` is `true`

```powershell
Powershell -Command 'setx -m APPIUM_SKIP_CHROMEDRIVER_INSTALL true'
```

Get list drivers installed

```
appium driver list --installed
```

`appium driver list` for the list of available support drivers.

**Note**: If your server is used by multiple users, and `npm` of your user profile is not present in `PATH`, the command `appium` was not found. You can use `appium` in the `APPIUM_HOME`

### Android Studio

Download and install the latest version that you can find.

By default, Android SDK will be installed to `C:\Users\%USERNAME%\AppData\Local\Android\Sdk`

However, similar to Appium, we will change the SDK location to a shared directory. For example, `D:\MobileTesting\android\Sdk` to make it independent from particular user profiles.

```powershell
mkdir D:\MobileTesting\android\Sdk
```

While installing, configure the SDK location, and ensure that these fundamental tools are selected for installation.

- Android SDK Command-line Tools (latest)
- Android Emulator
- Android SDK Platform-Tools

**Note**: If you have done the installation before using the default SDK location, You can change the SDK directory via `SDK Manager` as the following steps

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/2f132829-728d-469d-a966-1fa03eb0b61c)

Change the Android SDK Location to the shared directory

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/94fc461e-2f4f-4a7e-a43b-54282016c7d5)

Based on the SDK location, we need to set in the System Environment variable `ANDROID_HOME` and add `PATH`

```powershell
Powershell -Command 'setx -m ANDROID_HOME \"D:\MobileTesting\android\Sdk\"'
```

```powershell
Powershell -Command 'setx -m Path \"$env:Path; %ANDROID_HOME%\emulator; %ANDROID_HOME%\platform-tools; %ANDROID_HOME%\cmdline-tools\latest\bin\; %ANDROID_HOME%\tools; %ANDROID_HOME%\tools\bin; \"'
```

To see the current PATH in the system variables

```powershell
Powershell -Command 'echo $env:Path'
```

In summary, below are all system variables already set following the above steps.

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/9603d66d-ba23-47ac-b8ad-9a44af34f2cf)

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/666ccfce-5260-4fce-8f91-d563c47ea3de)

### Create emulator

Via Device Manager in Android Studio, create your emulator with a name.

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/a98fb98b-85c1-4663-beb0-950b202f6d8b)

Or, you can create the emulator via the SDK command-line tools as below

- Download image Android-API version, replace your needed API version

```powersheel
sdkmanager --install "system-images;android-34;google_apis_playstore;x86_64"
```

To see list of `system-images` are available via

```powershell
sdkmanager --list | Select-String -Pattern "system-images"
```

- Create an emulator

```powershell
avdmanager --verbose create avd --force --name "test-emulator-1" --package "system-images;android-34;google_apis_playstore;x86_64" --tag "google_apis_playstore" --abi "x86_64" --device "pixel_8"
```

To see the list of available devices for creation `avdmanager list device`

Default emulator configs location `C:\Users\%USERNAME%\.android\avd\test-emulator-1.avd\config.ini`. You are able to config your emulator further.

Get list of emulators created

```powershell
avdmanager list avd
```

### Start the emulator

`emulator` is already set in the system PATH, you can start the emulator via the command line with input `@emulator_name`. For example:

```powershell
emulator @test-emulator-1
```

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/9054578e-e654-4232-be04-203d9eb4d169)

### Configure Chrome driver for Appium

This is needed if you are testing with a backward Chrome version that Chromedriver is not downloaded automatically.

Create a directory for the Chrome driver if it is not present yet

```powershell
Powershell -Command 'mkdir $env:APPIUM_HOME\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win'
```

Navigate to that directory in terminal

```powershell
cd $env:APPIUM_HOME\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win
```

> PS D:\MobileTesting\appium\node_modules\appium\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win

Download the particular Chome driver version needed for that directory. Link for Chrome driver in section [References](#References). For example

```powershell
curl https://chromedriver.storage.googleapis.com/113.0.5672.63/chromedriver_win32.zip -o chromedriver_113.zip
```

Extract the downloaded zip file

```powershell
Expand-Archive -Force .\chromedriver_113.zip -DestinationPath .\
```

Remove the zip file after extracting done

```powershell
rm .\chromedriver_113.zip
```

### Katalon Studio

By default, the `Appium Directory` in Katalon will refer to system env `APPIUM_HOME`

You can configure the `Appium Directory` in Window > Katalon Studio Preferences > Katalon > Mobile

Now, you can run WebUI tests on the emulator browser

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/64b8ded2-c76b-4a8c-8134-782f84555118)

Select the emulator that is connecting

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/fd6067fa-62af-446c-97ff-94fa3ae9748b)

Execute the test on the emulator

![image](https://github.com/NDViet/katalon-test-mobile/assets/23253546/ce5e5554-9e98-454a-97f0-3ee80ed1eafb)

If you face an error related to `No Chromedriver found that can automate Chrome '<chrome_version>'`. Refer to: https://docs.katalon.com/katalon-studio/troubleshooting/troubleshoot-mobile-automated-testing/no-chromedriver-found-that-can-automate-chrome-chrome_version

### Katalon Runtime Engine