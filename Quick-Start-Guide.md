We'll be going over how to download and install `WheelsTrainer` along with the basic settings and controls.

## Installation
### Downloading WheelsTrainer
1. From the WheelsTrainer public repository, you can view the `README.md` including general steps for installation and usage of the app.

2. On the right side of the repository page, under the `About` section, you can navigate to the page for the latest [release](https://github.com/FooChilde/WheelsTrainer/releases).

![GitHub WheelsTrainer repo main branch page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/git-main.PNG?raw=true)

3. On the latest release page, in the list of `Assets`, you can download the binary (.exe/.dmg) for your operating system. Please select the appropriate file for your Windows 64-bit or macOS 64-bit environment.

![Releases page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/release.PNG?raw=true)

### Installing WheelsTrainer
4. Follow the app's installation steps. After `WheelsTrainer` is installed, you can find it in the Start Menu or as a shortcut on the Desktop for Windows. For macOS, you can find `WheelsTrainer` in your Applications folder. Then, right-click on the Applications folder, select "New Terminal at Folder" and enter the command `xattr -c /applications/wheelstrainer.app`. This writes an attribute to the downloaded copy of the app that allows it to bypass gatekeeper and open despite it not containing an Apple Developer Certificate.

### Downloading IW-OSC
[NOTE: For those with Mouse-Style controllers, you may skip this step.]

5. On the NODO Film Systems website, you can find a download page for the [IW-OSC Companion App](https://nodo.film/iw-osc). This will convert our inputs from the Inertia Wheels into Open Sound Control messages for `WheelsTrainer`. Download the appropriate version for your operating system.

![NODO IW-OSC Download page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/nodo-iw-osc.PNG?raw=true)

## Usage
### Configuring the NODO Inertia Wheels
[NOTE: For those with Mouse-Style controllers, you may skip this section.]

6. Next, you'll need to start up our OSC server. Make sure your NODO Inertia Wheels are powered up and that they are in the correct mode by navigating to `MENU > Output > Remote Head > IW-OSC`. Ensure the Inertia Wheels Wireless Receiver is plugged in to one of your computer's USB ports. If this is your first time connecting the Wireless Receiver to your computer, you may need to install the correct drivers, which you can find [here](https://nodo.film/driver).

7. Open the IW-OSC Companion App and select the appropriate Serial Port for your Wireless Receiver.

![IW-OSC Companion App](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc1.PNG?raw=true)

![IW-OSC Serial Port dialog](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc2.PNG?raw=true)

8. IW-OSC automatically populates with your computer's `Local IP Address` and the default port `1234`. IW-OSC should also use the `Raw Integers` Format Setting by default, but please verify these settings. Also ensure that the channels `/pan`, `/tilt` and `/roll` are selected by having the checkboxes ticked.

9. Click the `Start` button to start the OSC server. The dot in the center of the window should turn green and display `Serial/OSC Active` below it. There should also be numerical values in the boxes next to the `/pan`, `/tilt` and `/roll` channels. If there are none, please ensure the Wireless Receiver is plugged in, drivers are installed -- if necessary -- and that the Inertia Wheels are powered and outputting to `Remote Head > IW-OSC`.

![IW-OSC Server Running](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc3.PNG?raw=true)

### Configuring WheelsTrainer
10. Start the `WheelsTrainer` app. If this is your first time launching, you'll need to activate your copy. Please enter the email address used to sign up for beta access. If you're having trouble with this step, please contact me on [Discord](http://www.discord.com/users/139956315316420608).

![WheelsTrainer Activation Window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/activate.PNG?raw=true)

11a. Once launched, you'll need to configure the settings for your controller type.

![WheelsTrainer Main Window at launch](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt1.PNG?raw=true)

From the top menu's `Options` tab, open the `Settings` window. First, you'll need to choose your controller type. For OSC-Compatible controllers, you'll need to make sure the `IP Address` and `Port` match the same settings from your OSC server in IW-OSC. You should also find a brief overview of the app's OSC behavior. Click the `Save Settings` button to accept and return to the main window.

![OSC Server Settings window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/settings-osc.PNG?raw=true)

11b. For Mouse-Style controllers, you should find a brief overview of the app's controls in this mode. Click the `Save Settings` button to accept and return to the main window.

![Mouse-Style Settings window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/settings-mouse.PNG?raw=true)

12a. Back in the main window, you should be ready to load/play your desired video and control the player with your controller. For Mouse-Style controllers, the green `STBY` field under the player should now be clickable. When clicked, the field should turn red and instead read `REC`, and will capture your cursor. To exit and regain control of your cursor, press the `Esc` key.

!['STBY' field clickable for Mouse-Style controllers](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt2.PNG?raw=true)

12b. For OSC-Compatible controllers, the green `STBY` field under the player indicates the OSC connection is open, but is not receiving any messages. If the field instead reads as red `REC`, this indicates our OSC connection is actively receiving messages. Please ensure your OSC server is sending `/pan`, `/tilt` and `/roll` messages on these correct channels for proper control over the player.

13. Below the player, there are a few controls and indicators. To the left, there is a `Load` button and a url input. Use these to load your desired video and auto-play. To the right, we have the Crosshairs and Frame Lines toggles. There are also two input fields here to set our custom ratio for the frame line overlays. Even further right, there are three sets of numerical values that show the degree properties being sent to the player. If your settings are configured correctly, these should be reacting to your controller movements. On the right side of the player, there is an FOV slider that changes the player's field of view. Slide it up/down to zoom in/out respectively.

![WheelsTrainer main window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt3.PNG?raw=true)

### Bug Report & Feedback
14. To report bugs, use the `Bug Report` window located in the `Help` tab to locate your app's console log. Include this in any bug reports posted to the GitHub Repo's Issues page. There is also a `Feedback` option in the `Help` tab, which links to a feedback form. Use this to rate your experience and make feature requests.

![Bug Report window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/bug-report.PNG?raw=true)