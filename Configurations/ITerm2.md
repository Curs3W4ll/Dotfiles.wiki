# ITerm2

Here you will find documentation about my ITerm2 configuration.

My ITerm2 configuration defines how the settings for ITerm2 (settings & profiles).

## Files and folders

> [!NOTE]
> These files are not automatically configured, in order to use this configuration, you will need to manually configure it.

- [`iterm2/com.googlecode.iterm2.plist`](https://github.com/Curs3W4ll/Dotfiles/blob/main/iterm2/com.googlecode.iterm2.plist)
- [`iterm2/profiles`](https://github.com/Curs3W4ll/Dotfiles/blob/main/iterm2/profiles)

## Dependencies

This ITerm2 configuration requires some things to be installed.

<details>
<summary>Hack font</summary>

[Hack - NerdFonts](https://www.nerdfonts.com/font-downloads) font must be installed and available on your machine.

---
</details>

## Configuration details

The `com.googlecode.iterm2.plist` file is the live-synced file use for global settings of ITerm2.  
To use it, go to ITerm2 preferences, in `General` > `Settings`, and check `Load settings from a custom folder or URL`, choose the folder `iterm2` (where the `com.googlecode.iterm2.plist` file is located.  
Files located in the `profiles/` directory are profiles configuration, they can be imported in `Profiles` under `Other actions...`, click `Import JSON Profiles...`.
