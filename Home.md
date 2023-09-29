# Preparation

An executable application can be built from the source code under Linux. 
Check out the code using Git and build it. 
It can be helpful to take a look at the CMake files. 
You can also try using the build.sh script.

# Scenarios

The following scenarios illustrate the usage of the wizard with a Varikey module.

In these examples, it is assumed that you are in the folder containing the precompiled program and can enter commands in the terminal.

:exclamation: Attention: Please consider the access permissions for the USB device; if necessary, use examples with `sudo`.

## All Options

The following command lists all available options.

```bash
./wizard --help
```

Possible output:

```bash
Usage: wizard [OPTION...]
gadget controller

  -d, --device=DEVICE        device path
  -l, --list=PATH            devices list
  -r, --reset                reset wizard device
  -u, --unique=UNIQUE        get unique gadget identifier
  -v, --verbose              more output
  -f, --font=FONT            set font size (check the docs)
  -m, --message=TEXT         show message string on gadget
  -x, --column=COLUMN        set the column for the next output (0-127)
  -y, --line=LINE            set the line for the next output (0-3)
  -i, --icon=ICON            draw predefined icon (check the docs)
  -b, --backlight=MODE       set the backlight mode (check the docs)
  -B, --backcolor=RGB        set the backlight color with hex RRGGBB (check the docs)
  -t, --temperature          show gadget processor temperature
  -?, --help                 Give this help list
      --usage                Give a short usage message
  -V, --version              Print program version
```
Specifying `-?`, `--help`, or `--usage` will lead to this output.

Specifying `-V` or `--version` indicates the tool's revision.

Both short and long forms of the options can be used.

## Listing Devices

```bash
./wizard -l /dev/hidraw
```

Please note that `/dev/hidraw` is a pattern; when executed, program searches for devices from `/dev/hidraw0` to `/dev/hidraw15`.

If devices are found, the unique identifier of one of the devices can be used in further scenarios.

## Reset target

The following command can be used to restart a VariKey module:

```bash
./wizard -d /dev/hidraw -u 1234567890 -r
```

## Processor Temperature

You can retrieve the processor temperature on the VariKey module using the following command:

```bash
./wizard -d /dev/hidraw -u 1234567890 -t
```

## Backlight

The following command can be used to set one of the predefined backlight modes:

```bash
./wizard -d /dev/hidraw  -u 1234567890 -b 0
```

Where the integer value for the `-b` option can be found in the VariKey documentation.

Currently, VariKey devices and the `wizard` tool support the following backlight modes:

| Parameter Value | Font Size | Commentary                |
|-----------------|-----------|---------------------------|
| 1               | medium    | Medium-speed color change |
| 2               | slow      | Slow color change         |
| 3               | turbo     | Fast color change         |
| 4               | constant  | Current color frozen, no change |
| 5               | not mounted | Rapidly blinking red, alarm or error |
| 6               | mounted   | Constant green; normal state |
| 7               | suspended | Green, slow blinking; warning |
| 8               | off       | Backlight off             |

The following command can be used to set one of the predefined backlight modes:

```bash
./wizard -d /dev/hidraw  -u 1234567890 -b 0
```

The following command can be used to directly set a color:

```bash
./wizard -d /dev/hidraw -u 1234567890 -B aabbcc
```

Where `aa` is a one-byte hexadecimal value for the red channel (0-ff), `bb` is a value for the green channel, and `cc` is a value for the blue channel.

For example, the value `ff0000` would set the backlight to red.

Note: The target color is slowly blended from the current color; there is no abrupt switch.

## Setting Output Position

The following command can be used to determine the position of a virtual cursor on the OLED display:

```bash
./wizard -d /dev/hidraw -u 1234567890 -x 0 -y 0
```

The integer value for the `-x` option (horizontal offset from the left display edge) can be specified in pixels.

The integer value for the `-y` option (vertical offset from the top display edge) can be specified in lines; one screen line is 8 pixels tall.

Attention: After the text output, the cursor position will be changed.

Attention: After the icon output, the cursor position will not be changed.

## Setting Font (Size)

The following command can be used to select one of the predefined fonts:

```bash
./wizard -d /dev/hidraw -u 1234567890 -f 0
```

Choosing a font also determines the size of the symbols.

The integer value for the `-f` option can be found in the VariKey documentation.

All subsequent outputs will be in the set font. 

The available fonts should come in the following sizes: small, normal, large, and huge. 
Another font with large special characters should also be available.

Currently, `wizard` supports the following fonts:

| Parameter Value | Font Size | Commentary |
|-----------------|-----------|------------|
| 1               | Small     | 7 cols, 8 rows |
| 2               | Normal    | 8 cols, 16 rows |
| 3               | Big       | 16 cols, 24 rows |
| 4               | Huge      | 24 cols, 32 rows; Not all symbols are defined (7-digits) |
| 5               | Symbol    | 16 cols, 16 rows; Only a few characters are defined |

In the [`pixel2code` project](https://github.com/HIDEngageLab/pixel2code), a pixel font editor is provided.

## Text Output

The following command can be used to display a text message on the screen:

```bash
./wizard -d /dev/hidraw -u 1234567890 -m "hello world"
```

The output covers all underlying areas.

Text output can be combined with cursor positioning and font selection, like so:

```bash
./wizard -d /dev/hidraw -u 1234567890 -x 0 -y 0 -f 0 -m "hello world"
```
Any fragments that extend beyond the screen's boundaries will be clipped at the edge of the display.

## Drawing Icons

The following command can be used to display an image at the current cursor position on the screen:

```bash
./wizard -d /dev/hidraw -u 1234567890 -i 0
```

The integer value for the `-i` option is an icon index and can be found in the VariKey documentation.

Icon output can be combined with cursor positioning:

```bash
./wizard -d /dev/hidraw -u 1234567890 -x 0 -y 0 -i 0
```

The output covers all underlying areas.

The cursor position is not moved during output.

Any fragments that extend beyond the screen's boundaries will be clipped at the edge of the display.
