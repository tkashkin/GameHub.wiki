**DOSBox** is an x86 PC DOS-emulator for running old DOS games or programs.

GameHub does support DOSBox.

##### Table of Contents  
- [Install](#install)  
- [Add a DOSBox Game to GameHub](#add-a-dosbox-game-to-gamehub)  
  - [Add the game to the List](#add-the-game-to-the-list)
  - [Enable DOSBox on it](#enable-dosbox-on-it)
- [Troubleshooting](#Troubleshooting)
  - [DOSBox not detected](#dosbox-not-detected)
  - [Old GOG Installers](#old-gog-installers)
  - [.conf not properly configured](#conf-not-properly-configured)
  - [No .conf file](#no-conf-file)

# Install

To use the DOSBox on your GameHub make sure that you have the DOSBox installed on your linux distribution.

If not, here is the command to install it on Ubuntu or Arch Linux:


> - Ubuntu: `sudo apt-get install dosbox`
>   - Make sure you have the Universe repositories enabled


> - Arch Linux: `sudo pacman -S dosbox`


# Add a DOSBox Game to GameHub

## Add the game to the List
### Install the game through the store
If the game that you want is already on your game list, just right click > Install.

![image](https://user-images.githubusercontent.com/11244067/60779203-2a230e80-a110-11e9-8097-9192faa1defc.png)

If not, see **Add the game manually**.

### Add the game manually
You can add the game manually:

Click on the top right "**+**" button:

![image](https://user-images.githubusercontent.com/11244067/60550916-eab78500-9cff-11e9-8f2f-d3cf8473e30d.png)

> **Name**: This name will be displayed on GameHub, choose whatever name you want

> **Executable**: Choose the game's executable file

> **Arguments**: Left it empty

> **Directory**: Don't worry, it will be filled after you choose a file on executable field

Then click on **Add Game** Button


## Enable DOSBox on it

Once added, go to game properties (right click on the game > Properties):
![image](https://user-images.githubusercontent.com/11244067/60551742-b1ccdf80-9d02-11e9-85ae-ac8be40a4ccf.png)
- Enable the **Force Compatibility Mode**
- Select the **DOSBox** on Compatibility layer.

That's it, you are ready to play.

**Note**: if DOSBox is not listed on Compatibility layer, see **Troubleshooting** for more details.

# Troubleshooting
## DOSBox not detected
Make sure DOSBox is properly installed on your system.

DOSBox is executed by `dosbox` command, it must be on `$PATH` to be detected.

## Old GOG Installers
Some old DOSBox game installers from GOG (maybe not limited to GOG) had a different way to call files inside it's `.conf`.

> The old installers call files from the same directory of it's .conf file: `.`.

> The new installer otherwise call files from the DOSBOX folder: `..`.

GameHub detects when the DOSBOX directory exists and start to use it as game directory to work with the new installers.

To make the old versions working just rename the `DOSBOX` folder to something else or just delete it.

## .conf not properly configured 
Most of games packed with DOSBox already have the DOSBox `.conf` file, if it exists, GameHub will launch the game with this file.

If the `.conf` file is not properly configured the game will probably fail to start, In this case take a look in the file itself, specially on `[autoexec]` section where the commands to be executed will be listed.

For more details on dosbox commands please access the DOSBox wiki:
- https://www.dosbox.com/wiki/Commands

## No .conf file

GameHub doesn't require a `.conf`, but if you need to execute specific commands maybe you want to create a `.conf` yourself:

### Create the file:

Open the terminal, go to the game directory and run dosbox:

$ `dosbox`

On dosbox run the following command:

Z:\\> `config -wc dosbox.conf`

### Configure the conf file:
Open `dosbox.conf` file with a text editor.

The last lines will look like this:
```
[autoexec]
# Lines in this section will be run at startup.
# You can put your MOUNT lines here.
```

After these lines is important to add the mount points and the file to be executed.

The game Pizza Tycoon would have the following lines:
```
MOUNT C "."
C:
CALL PIZZA.BAT
EXIT
```