## Overview

With the power of command line, we can simplify to bring the WebUI tests on mobile browser with Appium and Katalon to execute on Jenkins pipelines.

![img.png](img.png)

## Setup and launch the Android emulator on Windows node.

![img_12.png](img_12.png)

The key tools need to be installed `Android Commandline Tools`. Via commandline, we can automate steps to interact with `sdkmanager`, `avdmanager`, `emulator` to download needed Sdk, platform, system image for virtual device creation, and then able to launch the emulator.

Refer to this [Jenkinsfile](../blob/master/jenkins/provision/Setup-Android-Emulator-Windows/Jenkinsfile)

## Setup Appium and drivers

![img_13.png](img_13.png)

Refer to this [Jenkinsfile](../blob/master/jenkins/provision/Setup-Appium-Drivers-Windows/Jenkinsfile)

## Execute tests on mobile browser

![img_14.png](img_14.png)

KRE command-line [syntax](https://docs.katalon.com/katalon-platform/execute/katalon-runtime-engine/command-line-syntax-in-katalon-runtime-engine)

Refer to this [Jenkinsfile](../blob/master/jenkins/controller/Test-Web-App-on-Mobile-Browser-in-Katalon/Jenkinsfile)