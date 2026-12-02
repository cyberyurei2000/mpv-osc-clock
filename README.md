# mpv-osc-clock

Displays the system clock as an on-screen clock in mpv.

![Screenshot1](./docs/assets/screenshot1.png)

## How to use?

By default, press the `c` key to display the clock for a brief time.

To toggle it permanently, press the `C` key.

#### Default keybinds

|  Key  |  Description                        |
|-------|-------------------------------------|
|  `c`  |  Enable the clock for a brief time  |
|  `C`  |  Enable the clock permanently       |
|  `;`  |  Make the clock translucent         |

## Setup

* Place the file `osc-clock.lua` inside the `/scripts` directory.
* *Optional:* Place `osc-clock.conf` inside the `/script-opts` directory to customize settings.
* *Optional:* If you want to use one of the fonts from `TV-TIMER-FONT-V1.zip`, place it inside the `/fonts` directory.

```
• Linux/BSD:  ~/.config/mpv/
• macOS:      ~/Library/Application Support/mpv/
• Windows:    C:\Users\%username%\AppData\Roaming\mpv\
```

### Folder Structure
```
mpv/
├── fonts/
├── script-opts/
│   └── osc-clock.conf
└── scripts/
    └── osc-clock.lua
```

For more details, see the [mpv documentation](https://mpv.io/manual/master/#files).

## Customization

You can change any aspect and behavior of the clock — check [Clock Customization](./docs/CUSTOMIZATION.md) for details on how to customize.

## Credits

The font pack `TV-TIMER-FONT-V1.zip` was made by the user [@tvoped](https://web.archive.org/web/20220320123906/https://twitter.com/tvoped/status/1466992257962487811) on Twitter.

You can get it in the [archive directory](./archive/) or from the releases page.

## License

This project is licensed under the __BSD 3-Clause License__ — See the [LICENSE](./LICENSE) file for more details.
