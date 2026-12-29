# BEACN Control for the Omarchy bar

Mix app audio on a BEACN Mix and tune a BEACN Mic from the Omarchy bar.

![BEACN Control panel beside an illustrated Mix](preview.png)

## Requirements

- Omarchy 4.6 or newer
- A BEACN Mix (`33ae:0004`) or BEACN Mic (`33ae:0001`). Mix Create and Studio are not supported.
- The [BEACN Control](https://github.com/itsNintu/beacn-control) app, 0.2.1 or newer. This plugin is its bar panel and runs the app's `beacnctl` command. The app is a separate Arch package, and installing it asks for your administrator password.

## Install

1. [Install the BEACN Control app](https://github.com/itsNintu/beacn-control#install). When its guide reaches the setup step, run `beacn-setup --no-bar` so the app leaves the bar to this plugin.
2. Add the plugin:

   ```sh
   omarchy plugin add https://github.com/itsNintu/omarchy-beacn-control.git --enable
   ```

**The mixer icon appears only while a supported device is plugged in.**

Already have the mixer icon? The app's own setup added this same plugin, so there is nothing more to install.

## Use

Click the mixer icon to open the panel. Drag a slider to change a level, click a channel icon to mute it, and click a channel name to choose what it controls. Press `?` for keyboard shortcuts and `Esc` to go back.

Opening the panel starts `beacnctl watch`, and closing it stops that command. The plugin makes no network requests.

## Update and remove

```sh
omarchy plugin update beacn.control
omarchy plugin remove beacn.control
```

Removing the plugin leaves the BEACN Control app and your settings in place. The app's guide covers removing those.

## License

[MIT](LICENSE). Icons are [Pixelarticons](https://github.com/halfmage/pixelarticons) by Gerrit Halfmann, also [MIT](Pixelarticons.LICENSE). This project is unaffiliated with BEACN.
