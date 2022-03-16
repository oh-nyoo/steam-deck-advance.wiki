# Running Non-Steam Games in Linux
Whenever you run a non-native game through Steam, you are using Proton (which uses wine) to make it work. This is great for Steam games but it won't help you with any non-steam games you wish to run.

There are several alternative Wine wrappers that Linux users can use:
* Lutris
* Bottles
* Play on Linux
* Wine (vanilla)

Things are unfortunately a bit tricker on SteamOS. I have tried using both Lutris and the flatpak version of Wine, but neither seemed to work for me. Play on Linux is a bit older and I did not attempt to use it. For this guide I currently recommend using **Bottles**.

I read news that Valve sent Lutris developers a Steam Deck to develop on and will be looking forward to trying out Lutris again in the future.

# Using Bottles to run Non-Steam Games in Steam OS
While I recommend `bottles` for Steam OS, it is not without its own bugs. However the bugs can be avoided enough to get things working. Follow the instructions closely to avoid encountering bugs.

1. Enter Desktop Mode on the Steam Deck
1. Open a terminal via `Applications` > `System` > `Konsole` or `Ctrl+Alt+T` on a keyboard
1. Install and run the `bottles` flatpak. The program will take a moment to start up.

    ```bash
    flatpak install flathub com.usebottles.bottles
    flatpak run com.usebottles.bottles
    ```
1. Create a bottle by clicking the `+` in the top left of the window.
   1. Choose a name for your bottle. I recommend picking a shorter name without spaces or special characters.
   1. Select the `Gaming` environment. I am not familiar enough explain the differences between the options but I'll stick with the default.
   1. Click on `Create` in the top right of the prompt.
   1. Click the `Close` button when finished.
   1. Exit out of bottles

1. Copy the application you wish to run to your bottle's C drive. By default your Bottle's filesystem will be installed to `/home/deck/.var/app/com.usebottles.bottles/<your bottle name>/drive_c`. See the following section for an example on how to do this.

## Copying files to your Bottle
There are many ways to copy files in SteamOS, including the GUI, the command line or even [FTP](Network-File-Transfer). In my example I will use the command line.

The game I am installing is called `WowowowKoroneBox v1.1.0_Windows` and my bottle is named `Test`. You will need to replace these values with the game you are installing and your bottle's name.

If you are interested you can download the game for free from here: https://tiannya.itch.io/wowowow-korone-box

```bash
cp -a "~/Downloads/WowowowKoroneBox v1.1.0_Windows/" /home/deck/.var/app/com.usebottles.bottles/Test/drive_c
```
You can test to see if you placed it correctly using the command line
* The `-b` flag specifies your bottle name
* The `-e` flag is the full path to your executable

```bash
flatpak run com.usebottles.bottles -b Test -e "/home/deck/.var/app/com.usebottles.bottles/data/bottles/bottles/Test/drive_c/WowowowKoroneBox v1.1.0_Windows/WOWOWOW KORONE BOX.exe"
```

If this starts your game, congratulations! You've got it working!

The next section will describe how to add the game to your Steam Library so you can run it directly from Game mode.

# Adding your Bottled Game to Steam

1. Click on the Steam icon in your taskbar and select `Library`
1. Click on `ADD A GAME` in the bottom left of your Steam window.
1. Click on `Add a Non-Steam Game...`
1. Click the checkbox next to `Bottles` within the program list
1. Click on `ADD SELECTED PROGRAMS`
1. In your Library, find and right-click on `Bottles` and select `Properties`
1. Rename the shortcut to the name of the game
1. Copy the `-b` and `-e` flags and arguments to the end of the Launch Options
1. Close the `Properties` window and click on `Play` to test that the game works
1. If that works, try it in gaming mode as well (don't forget to set a controller profile if you need one)

Next can customize how your game looks in your library. Instructions on how to do this are [here](Setting-Custom-Art)

![Screenshot](https://user-images.githubusercontent.com/89469526/158499566-1da9f789-ff25-4144-9743-e18b90c5d983.png)



