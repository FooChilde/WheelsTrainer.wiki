We'll be going over how to download and install `WheelsTrainer` along with the IW-OSC app, which will let us use our NODO Inertia Wheels as a controller.

## Installation
### Downloading WheelsTrainer
1. From the WheelsTrainer public repository, you can view the `README.md` including general steps for installation and usage of the app.

2. On the right side of the repository page, under the `About` section, you can navigate to the page for the latest [release](https://github.com/FooChilde/WheelsTrainer/releases).

![GitHub WheelsTrainer repo main branch page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/git-main.PNG?raw=true)

3. On the latest release page, in the list of `Assets`, you can download the binary (.exe/.dmg) for your operating system. Please select the appropriate file for your Windows 64-bit or macOS 64-bit environment.

![Releases page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/release.PNG?raw=true)

### Installing WheelsTrainer
4. Follow the app's installation steps. After `WheelsTrainer` is installed, you can find it in the Start Menu or as a shortcut on the Desktop for Windows. For macOS, you can find `WheelsTrainer` in your Applications folder.

### Downloading IW-OSC
5. On the NODO Film Systems website, you can find a download page for the [IW-OSC Companion App](https://nodo.film/iw-osc). This will convert our inputs from the Inertia Wheels into Open Sound Control messages for `WheelsTrainer`. Download the appropriate version for your operating system.

![NODO IW-OSC Download page](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/nodo-iw-osc.PNG?raw=true)

## Usage
### Configuring the NODO Inertia Wheels
6. Next, we'll need to start up our OSC server. Make sure your NODO Inertia Wheels are powered up and that they are in the correct mode by navigating to `MENU > Output > Remote Head > IW-OSC`. Ensure the Inertia Wheels Wireless Receiver is plugged in to one of your computer's USB ports. If this is your first time connecting the Wireless Receiver to your computer, you may need to install the correct drivers, which you can find [here](https://nodo.film/driver).

7. Open the IW-OSC Companion App and select the appropriate Serial Port for your Wireless Receiver.

![IW-OSC Companion App](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc1.PNG?raw=true)

![IW-OSC Serial Port dialog](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc2.PNG?raw=true)

8. IW-OSC automatically populates with your computer's `Local IP Address` and the default port `1234`. IW-OSC should also use the `Raw Integers` Format Setting by default, but please verify these settings. Also ensure that the channels `/pan`, `/tilt` and `/roll` are selected by having the checkboxes ticked.

9. Click the `Start` button to start the OSC server. The dot in the center of the window should turn green and display `Serial/OSC Active` below it. There should also be numerical values in the boxes next to the `/pan`, `/tilt` and `/roll` channels. If there are none, please ensure the Wireless Receiver is plugged in, drivers are installed -- if necessary -- and that the Inertia Wheels are powered and outputting to `Remote Head > IW-OSC`.

![IW-OSC Server Running](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/iw-osc3.PNG?raw=true)

### Configuring WheelsTrainer
10. Start the `WheelsTrainer` app. If this is your first time launching, you'll need to activate your copy. Please enter the Activation Code emailed to you for the current release's version. If you can't find it or are having trouble with this step, please contact me on [Discord](http://www.discord.com/users/139956315316420608).

![WheelsTrainer Activation Window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/activation.PNG?raw=true)

11. Once launched, we may need to configure our connection to the IW-OSC server. Click the `OSC Settings` button near the bottom right corner of the player. In the `OSC Server Settings` window, make sure that the `IP Address` and `Port` match our existing settings from the IW-OSC Companion App and click the `Save Settings` button.

![OSC Server Settings window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt2.PNG?raw=true)

12. Once `WheelsTrainer` in launched and our OSC Server Settings are verified, the YouTube player should be controlled by the NODO Inertia Wheels. You can verify this by checking if there are degree values in the `Pan:`, `Tilt:` and `Roll:` fields under the player, and that they change with input from the Inertia Wheels. The FOV Slider just to the right should allow you to change the YouTube player's field of view. Furthermore, any spherical video on YouTube can be loaded into the player: simply copy/paste the video's url into the `URL:` field near the bottom left of the player. Click the `Load` button and your video should automatically play.

![WheelsTrainer YouTube player window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt1.PNG?raw=true)

### Bug Report & Feedback
13. There are multiple ways of giving feedback, but the most direct is to contact me on [Discord](http://www.discord.com/users/139956315316420608). To report bugs, use the `Bug Report` window located in the `Help` tab to locate your app's console log. Attach this to our chat thread for better troubleshooting.

![Bug Report window](https://github.com/FooChilde/WheelsTrainer/blob/main/WTInstallGuide/wt3.PNG?raw=true)