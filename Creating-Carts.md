# Cart media

SD cards are the preferred media because they look and feel like game cartridges, are mostly uniform in design, and have a flat surface to which labels can be applied.

Unfortunately, SD cards are not very fast. But for most games a speed class of C10/U1 is sufficient. Anything lower and reading as well as writing carts becomes very slow.

# Create cart
1. Format your media with the ext4 Linux file system.
2. Copy the game files to the storage media, storing the game files in a standard location such as a folder named "content" is recommended. If the game must be installed, use Wine, Proton, Heroic Launcher, or others to install the game, then copy the game files to the storage media. A tool to easily install games directly to storage media is currently in development.
3. Find a 32x32 or 64x64 icon in PNG format. Some sources for icons are https://steamgriddb.com or https://steamdb.info
4. Copy your desired runtime file to the storage media
5. Using the reference below create a ``.kzi`` (kazeta info) file on the storage media

# KZI Reference
A file on the cart with the extension ``.kzi`` tells Kazeta how to launch the game. The filename can be anything, but using a consistent name such as ``cart.kzi`` is recommended.

The file has a single key and value per line with the ``=`` symbol separating them. The available keys are:
 - **Name**: The display name of the game
 - **Id**: A user specified id for the game, this should be unique among all your games and should not contain any spaces or other special characters
 - **Exec**: The executable/command to run the game
 - **Icon**: The path to the icon (must be PNG format)
 - **GamescopeOptions**: Additional options to pass to gamescope
 - **Runtime**: The name of the runtime to use to launch the game ([Download runtime files](https://github.com/kazetaos/kazeta/wiki/Runtimes))


### Linux example
```
Name=Shovel Knight
Id=shovel-knight
Exec=./ShovelKnight
Icon=icon.png
GamescopeOptions=--filter pixel --scaler integer
Runtime=linux
```

### Windows example
```
Name=Shovel Knight
Id=shovel-knight
Exec=ShovelKnight.exe
Icon=icon.png
GamescopeOptions=--filter pixel --scaler integer
Runtime=windows
```

## Field details
### Name
The name is the official name of the game. It may contain spaces and other special characters. Not all special characters can be rendered by the font used by the Kazeta bios.

### Id
This field is very important, it must be unique between all of your games, otherwise save data will be overwritten.
It should only contain lower case letters and numbers and ``-``.
You can set any id, however, using the game's name as a basis is recommended.

### Exec
This field specifies the executable to use to run the game.

#### Windows Exec
For Windows games it should include the path to the exe, for example ``content/ShovelKnight.exe``. Launch options for the game can be appended after the executable name.

#### Linux Exec
When using no runtime or using the Linux runtime, usually directly specifying the directory does not work, instead use the following pattern:
``cd content && ./ShovelKnight``

This changes the directory to the ``content`` directory where the game is stored in this example and then runs the game.

You can also specify environment variables for the game to use, for example:
``VAR=1 ./ShovelKnight``

### Icon
This field specifies the path to the icon. The icon must be in PNG format. A size of 64x64 or 32x32 is recommended.

This icon is displayed in the Kazeta bios screen to represent game save data on the screen.

### GamescopeOptions

Anything in this field is applied directly as options to gamescope. You can use this to set a specific resolution, filter or scaling algorithm, and more. See the full list of [available options for details](https://github.com/kazetaos/kazeta/wiki/Gamescope-Options).

### Runtime
This field tells Kazeta what runtime to use to run the game. Runtimes provide a compatibility layer for games that do not run on the system natively. There are three runtimes: Windows, Linux, and the built-in default "None" (empty) runtime.

Runtime files look like "windows-1.0.kzr" and "linux-1.0.kzr".

When specifying the runtime, you can include the name only, e.g. "windows" or "linux", include the version, e.g. "windows-1.0", or specify the full filename.

[Download runtime files](https://github.com/kazetaos/kazeta/wiki/Runtimes)

[Read more technical details about runtimes](https://github.com/kazetaos/kazeta/wiki/Technical-Details#runtimes)


# Labels

Labels for SD cards are roughly 2 x 2.5 cm. You can purchase sticker labels around that size online and print, or hand write game titles and affix the labels to your SD cards.

For a premium look and feel, find a local or online print service that can print stickers for you. However, it may be difficult to find a service that is economical.