## Connecting to DragonRealms
To connect to DragonRalms using Genie 4 for the first time:
1. Go to `File > Connect`.
2. Enter your Play.net account name, password, and the character name that you want to connect to.
3. From the Game dropdown, select the instance of Dragonrealms you want to connect to. The abbreviations are:
    1. DR: Dragonrealms Prime
    2. DRX: Platinum
    3. DRF: The Fallen
4. If you are trying to connect to the Test instance, manually type "DRT" in this field.
5. Optionally choose whether to save your password to this profile. Your password will be encrypted and saved locally. **WARNING: If you select this option, anyone with access to your computer can connect to your character without being prompted to input a password.**
6. Click "Connect".
7. It’s advised that you save a profile for each one of your characters, so you can connect easier in the future. See the Profiles section for more information.

## Profiles
Profiles store connection and some configuration settings specific to each individual character to your computer for future use. This lets you use the "Connect Using Profile" or #connect options without retyping your account details every time you want to connect to the game.

Once you have a character connected, go to `Profile > Save Profile`. This profile will save as your character name followed by the Game instance, such as "JoeDR" or "JaneDRX".

To connect to the game using a saved profile, go to `Connect > Connect Using Profile` and select the character and game instance from the list of saved profiles. If you did not choose to save your password to the profile, you will be prompted to enter it before you can connect.

You can also connect to a specific profile through the command line with `#connect JoeDR`.



## Lich Connect
Genie 4 has the ability to connect to Lich without needing to launch Lich through a terminal first.

Review your Lich file settings by typing `#lichconnect` or `#ls` in the command prompt. The default settings are:

```
Cmd Path:         C:\Windows\System32\cmd.exe
Ruby Path:         C:\ruby4lich\bin\ruby.exe
Lich Path:         C:\ruby4lich\lich.rbw
Lich Arguments:    --genie --dragonrealms
Lich Start Pause:  5
Lich Server:       localhost
Lich Port:         11024
```
To update any of these settings, use the following commands.
```
#config {cmdpath} {path here}
#config {rubypath} {path here}
#config {lichpath} {path here}
#config {licharguments} {arguments here}
#config {lichstartpause} {pause here}
#config {lichserver} {server here}
#config {lichport} {port here}
```
Once you make any changes, save the configuration with `#config save`.

Once your settings are correct, you can connect to Lich and Dragonrealms at the same time using `#lichconnect CharacterNameDR` or `#lc CharacterNameDR`. This requires that you already have a [profile](#profiles) saved for that character.

For assistance with installing or using Lich, please visit the [Lich Discord](https://discord.gg/uxZWxuX).