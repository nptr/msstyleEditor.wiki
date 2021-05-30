## Themes
Themes are the overarching configuration items. They are a selection of mouse cursor, wallpaper, some system icons,
sound schema and the actual visual style. It's what you can select and see in the "Personalization" control panel. Technically
they are simple text files located in `C:\Windows\Resources\Themes`. Creating customized themes is easy, but you are limited to these
basic settings. The interesting things are inside the visual styles.

## Visual Style
Visual styles define a great part of the appearance of the user interface. Unfortunately Microsoft doesn't provide users access to visual styles and
doesn't even make use of them or their capabilities very often. They are binary files located in `C:\Windows\Resources\Themes\<folder>\<name>.msstyles` and require tools such as msstyleEditor to modify.

Understanding the logical structure of visual styles is crucial when using this program. Fortunately its quite simple. A visual style consists of
classes, parts, states and properties. Properties are the actual configuration parameters while classes, parts and states provide structure.
The figure below should give you a good idea how visual styles work.
```bash
├─ Class 1 (e.g. Button, Window)
│   └─ Part 1 (e.g. Pushbutton, Left Frame)
│      ├─ State 1 (e.g. Pressed, Disabled)
│      └─ State 2
│          ├─ Property 1 (e.g. BackgroundColor, Margins)
│          └─ Property 2
├─ Class 2
│    ├─ Part 1
│    └─ Part 2
└─ Class 3
```

This is basically what you see in msstyleEditor. No abstraction over the internals is done. Things are named and structured as they were by the developers at Microsoft.

## Classes, Parts, States and Properties