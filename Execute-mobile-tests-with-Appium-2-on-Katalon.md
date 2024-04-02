<!-- TOC -->
* [The reason should use Appium 2](#the-reason-should-use-appium-2)
* [Execute Mobile tests with Appium 2 on Katalon](#execute-mobile-tests-with-appium-2-on-katalon)
  * [Requirements](#requirements)
  * [Systems](#systems)
  * [References](#references)
  * [Installation & Configuration](#installation--configuration)
    * [Node.js and NPM](#nodejs-and-npm)
    * [Appium](#appium)
    * [Appium drivers](#appium-drivers)
      * [Appium UiAutomator2 Driver](#appium-uiautomator2-driver)
      * [Appium ChromeDriver](#appium-chromedriver)
    * [Android Studio](#android-studio)
      * [Install Android SDK & Tools](#install-android-sdk--tools)
      * [Create emulator](#create-emulator)
      * [Start the emulator](#start-the-emulator)
    * [Katalon Studio](#katalon-studio)
    * [Katalon Runtime Engine](#katalon-runtime-engine)
<!-- TOC -->

# The reason should use Appium 2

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

# Execute Mobile tests with Appium 2 on Katalon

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
- ChromeDriver: https://github.com/appium/appium-chromedriver
- Inspector: https://github.com/appium/appium-inspector
- Ecosystem: https://appium.io/docs/en/latest/ecosystem/

Android Studio:
- Download: https://developer.android.com/studio
- SDK Tools: https://developer.android.com/tools

## Installation & Configuration

### Node.js and NPM

Following https://nodejs.org/en/download to download and install Node.js and NPM bundled.

Ensure that once installed successfully, you can see its versions on the command line.

### Appium

To download and install Appium globally via NPM, on the command line, run the following command

```Bash
npm install -g appium
```

To check what's root directory where packages are installed globally by running the command `npm root -g`

For example, by default Appium is installed globally to `C:\Users\%USERNAME%\AppData\Roaming\npm\node_modules\appium`

Now, we set up a shared directory with Appium so other users can use it. This also makes the tools independent of particular user profiles.

```Bash
mkdir "D:\MobileTesting\appium"
```

```Bash
cd "D:\MobileTesting\appium"
```

```Bash
npm install appium
```

With those commands, `appium` is installed locally to `D:\MobileTesting\appium`.

In the System Environment, `APPIUM_HOME` variables need to be set

```Bash
Powershell -Command 'setx -m APPIUM_HOME \"D:\MobileTesting\appium\node_modules\appium\"'
```

Notes:
- `setx -m` requires PS is opened as `Run as Administrator`.
- Anytime you set a new system environment, you need to open a new command-line shell to take a new env update.
- Enable Long Paths for file names (require `Run as Administrator`)

```Bash
REG ADD "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
```

### Appium drivers

#### Appium UiAutomator2 Driver

`Appium UiAutomator2 Driver` is part of the Appium mobile test automation tool, it is a test automation framework for Android devices.
UiAutomator2 Driver automates native, hybrid and mobile web apps.
UiAutomator2 Driver proxies most of the commands to Android emulators and real devices.

To install the latest versions of the Appium UiAutomator2 driver to the `APPIUM_HOME`, run the following command

```Bash
cd (Powershell -Command "echo $env:APPIUM_HOME\..\.bin")
```

> D:\MobileTesting\appium\node_modules\\.bin

```Bash
.\appium driver install uiautomator2
```

**Note**: If you get an error while installing, let's follow the instructions to set a system environment `APPIUM_SKIP_CHROMEDRIVER_INSTALL` is `true`.
Then install driver `uiautomator2` again as above command

```Bash
Powershell -Command 'setx -m APPIUM_SKIP_CHROMEDRIVER_INSTALL true'
```

Notes:

- Get list drivers installed

```Bash
appium driver list --installed
```

- Get list of available support drivers

```Bash
appium driver list
```

#### Appium ChromeDriver

`Appium ChromeDriver` is a bundle in part of UiAutomator2, it is used to automate Chrome/Chromium-based browsers and web views using Hybrid Mode approach.

Configure this manually in case:
- If you install `UiAutomator2` with skip download ChromeDriver by set env `APPIUM_SKIP_CHROMEDRIVER_INSTALL` is `true`
- If you are testing with a backward Chrome version that Chromedriver is not downloaded automatically.

Create a directory for the Chrome driver if it is not present yet

```Bash
Powershell -Command 'mkdir $env:APPIUM_HOME\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win'
```

Navigate to that directory in terminal

```Bash
cd (Powershell -Command "$env:APPIUM_HOME\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win")
```

> PS D:\MobileTesting\appium\node_modules\appium\node_modules\appium-uiautomator2-driver\node_modules\appium-chromedriver\chromedriver\win

Download the particular ChomeDriver version needed for that directory. Link for Chrome driver in section [References](#References). For example

```Bash
curl https://chromedriver.storage.googleapis.com/113.0.5672.63/chromedriver_win32.zip -o chromedriver_113.zip
```

Extract the downloaded zip file

```Bash
Expand-Archive -Force .\chromedriver_113.zip -DestinationPath .\
```

Remove the zip file after extracting done

```Bash
rm .\chromedriver_113.zip
```

### Android Studio

#### Install Android SDK & Tools

Download and install the latest version that you can find.

By default, Android SDK will be installed to `C:\Users\%USERNAME%\AppData\Local\Android\Sdk`

However, similar to Appium, we will change the SDK location to a shared directory. For example, `D:\MobileTesting\android\Sdk` to make it independent from particular user profiles.

```Bash
mkdir D:\MobileTesting\android\Sdk
```

While installing, configure the SDK location, and ensure that these fundamental tools are selected for installation.

- Android SDK Command-line Tools (latest)
- Android Emulator
- Android SDK Platform-Tools

![img.png](img_11.png)

**Note**: If you have done the installation before using the default SDK location, You can change the SDK directory via `SDK Manager` as the following steps

![img.png](img_10.png)

Change the Android SDK Location to the shared directory

![img_1.png](img_1.png)

Based on the SDK location, we need to set in the System Environment variable `ANDROID_HOME` and add `PATH`

```Bash
Powershell -Command 'setx -m ANDROID_HOME \"D:\MobileTesting\android\Sdk\"'
```

```Bash
Powershell -Command 'setx -m Path \"$env:Path; %ANDROID_HOME%\emulator; %ANDROID_HOME%\platform-tools; %ANDROID_HOME%\cmdline-tools\latest\bin\; %ANDROID_HOME%\tools; %ANDROID_HOME%\tools\bin; \"'
```

To see the current PATH in the system variables

```Bash
Powershell -Command 'echo $env:Path'
```

In summary, below are all system variables already set following the above steps.

![img_2.png](img_2.png)

![img_3.png](img_3.png)

#### Create emulator

Via Device Manager in Android Studio, create your emulator with a name.

![img_4.png](img_4.png)

Or, you can create the emulator via the SDK command-line tools as below

- Download image Android-API version, replace your needed API version

```powersheel
sdkmanager --install "system-images;android-34;google_apis_playstore;x86_64"
```

- Create an emulator

```Bash
avdmanager --verbose create avd --force --name "test-emulator-1" --package "system-images;android-34;google_apis_playstore;x86_64" --tag "google_apis_playstore" --abi "x86_64" --device "pixel_8"
```

**Notes:**

- To see list of `system-images` are available via

```Bash
sdkmanager --list | Select-String -Pattern "system-images"
```

- To see the list of available devices for creation `avdmanager list device`

Default emulator configs location `C:\Users\%USERNAME%\.android\avd\test-emulator-1.avd\config.ini`. You are able to config your emulator further.

- Get list of emulators created

```Bash
avdmanager list avd
```

#### Start the emulator

`emulator` is already set in the system PATH, you can start the emulator via the command line with input `@emulator_name`. For example:

```Bash
emulator @test-emulator-1
```

![img_5.png](img_5.png)

### Katalon Studio

Download and install Katalon: https://download.katalon.com/installer/9x/KatalonSetup.exe

By default, the `Appium Directory` in Katalon Studio Preferences will use to system env `APPIUM_HOME`

You can double-check the `Appium Directory` in Window > Katalon Studio Preferences > Katalon > Mobile

Now, you can run WebUI tests on the emulator browser

![img_8.png](img_8.png)

Select the emulator that is connecting

![img_9.png](img_9.png)

Execute the test on the emulator

![img_7.png](img_7.png)

If you face an error related to `No Chromedriver found that can automate Chrome '<chrome_version>'`.
It could be a mismatch version between Chrome browser in emulator and ChromeDriver in Appium.
Refer to section [Appium ChromeDriver](#appium-chromedriver) to update a proper ChromeDriver version

### Katalon Runtime Engine

Download `Katalon Runtime Engine` and extract it in a directory

```Bash
mkdir D:\MobileTesting\katalon
```

```Bash
cd D:\MobileTesting\katalon
```

```Bash
curl https://download.katalon.com/9.3.2/Katalon_Studio_Engine_Windows_64-9.3.2.zip
```

```Bash
Expand-Archive -Force .\Katalon_Studio_Engine_Windows_64-9.3.2.zip -DestinationPath .\
```

Execute tests by using KRE. For example

```Bash
D:\MobileTesting\katalon\Katalon_Studio_Engine_Windows_64-9.3.2\katalonc.exe ^
-noSplash -runMode=console -projectPath="my\project\directory" ^
-testSuitePath="Test Suites\my_test_suite" ^
-retry=0 -statusDelay=15 -executionProfile="Regression" ^
-browserType="Android" -deviceId="emulator-5554" ^
-apiKey="replace_my_api_key_to_activate_license_and_testops_integration" ^
--config -webui.autoUpdateDrivers=false
```

Notes:
- By default, the emulator runs on port `5554`. In case there are multiple emulators are running in the same host, those would run on different ports.
- In Katalon, it will detect list of emulators with naming convention `emulator-<port>`.
So, with the static value in command `-deviceId="emulator-5554"`, ensure the first emulator is running in the host.