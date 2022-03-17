# Using a keyboard and mouse from one PC on another
There are several programs that allow you to use your mouse and keyboard from your desktop on other devices on your network. Some will even share the screen of the desktop you are connected to (this guide will not do this).

The method I use personally is `barrier`. 

Unfortunately `barrier` has issues when running on SteamOS. It does not work out of the box like it would on a Windows/Linux/MacOS desktop. This guide will show you how to get it working.

When writing this guide, I was connecting the mouse and keyboard from a Linux desktop to the Steam Deck, so take it with a grain of salt when you use the Windows or MacOS versions of `barrier`.

# Installing Barrier on your Desktop PC

Windows and MacOS installers can be downloaded here: https://github.com/debauchee/barrier/releases

On Linux you can install the flatpak version of `barrier` using the following command and allow it to install:

```bash
flatpak install flathub com.github.debauchee.barrier
```

# Installing Barrier on your Steam Deck

1. Enter Desktop Mode on the Steam Deck
1. Open a terminal via `Applications` > `System` > `Konsole` or `Ctrl+Alt+T` on a keyboard
1. Enter the following command and allow it to install:

```bash
flatpak install flathub com.github.debauchee.barrier
```

# Using Barrier
Barrier uses a server-client architecture where the mouse and keyboard are physically connected to the server transmitted over the network to the clients. Both the server and the client require some setup.

## Configuring the Barrier Server on your Desktop PC
Configuring Barrier server on the Desktop PC uses the same process you would use when connecting to normal devices.

1. Start Barrier on your desktop PC
1. Check the checkbox next to `Server (share this computer's mouse and keyboard)`
1. Click on the `Configure interactively` radio button
1. Click on the `Configure Server...` button
1. In the `Server Configuration` window that appears, drag a monitor from the top right to the large open space. Position it as if it were in the direction of a monitor you would want to be able to mouse over to
1. Double-click the monitor to open its `Screen Settings`. Change the `Screen name` to the hostname of your Steam Deck: **steamdeck**
1. Click on `OK` to close the `Server Configuration` window

## Running the Barrier Server on your Desktop PC
After configuring the Barrier server, whenever you want to run the server, simply start Barrier on your desktop PC and do the following.
1. In the main `Barrier` window, click on `Start` if Barrier is not running, or click on `Reload` if it is already running

## Starting the Barrier Client from your Steam Deck
Running Barrier client requires strange sequence of commands. I am not sure why it is required, but you must do it every time.
1. Enter desktop mode
1. Start Barrier from the applications menu. It is categorized under `Utilities`
1. Click on the `Stop` button if Barrier is running
1. Check the checkbox next to `Server (share this computer's mouse and keyboard)`. Yes, that's right. The server option
1. Click on the `Start` button
1. Open a second instance of Barrier from the applications menu. The title bar will say `Barrier <2>`.
1. Click on the `Stop` button if Barrier is running
1. Check the checkbox next to `Client (use another computer's mouse and keyboard)`
1. Uncheck the checkbox next to `Auto config`
1. Set the server IP to **localhost**
1. Click on the `Start` button
1. After a few seconds, a window should appear named `Security question`. When this happens, click on `No`
1. In the main window of `Barrier <2>` change the `Server IP` to the IP address of your Barrier server (Desktop PC). You can find this IP address in the Barrier window on your server (Desktop PC).
1. If the window named `Security question` appears, click on `Yes`
1. You should now be able to mouse your cursor from your Desktop PC to your Steam Deck and type in the Steam Deck while your cursor is in the Steam Deck's screen.
1. You may close the `Barrier` window server running on your Steam Deck by right-clicking (left trigger) it's icon in the tray and selecting Quit, or using `Ctrl+Q` to quit.

https://user-images.githubusercontent.com/89469526/158715033-621fcd9e-6072-43bd-977e-ee89a4379083.mp4
