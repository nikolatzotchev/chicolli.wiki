# Configuration File
After starting the application for the first time, a default configuration will be generated.

```json
{
  "line_thickness": 2.0,
  "draw_keybind": "1",
  "arrow_keybind": "2",
  "reverse_arrow_keybind": "3",
  "rectangle_keybind": "4",
  "disable_drawing": "d",
  "color_r": "r",
  "color_g": "g",
  "color_b": "b",
  "color_chooser": "c"
}
```

All the different tools will be described in separate sections, if you are looking for details go check it there.

The configuration file must not list every tool, so for example, the following is the minimal configuration file that can be present:

```json
{
  "line_thickness": 2.0
}
```

By having this, the only thing that chicolli will do once is started is to draw on the screen until the right mouse button is pressed.

As of right now, only **single** char shortcuts can be configured for the tools. (The keyboard is exclusive to the application, so this should not be a huge concern)
# Cursors

The tool supports different cursors for the tools, in order to change the cursor one has to add the cursor file to the directory `cursors` in the configuration directory.
As of right now, 3 different cursors are supported:
* pencil
* arrow
* rectangle

An example cursors can be found in the repository in the [cursors folder](https://github.com/nikolatzotchev/chicolli/tree/master/cursors).(just copy it to the chicolli config folder).

By default, there will be no change in the cursor, the behaviour of gtk4_layer_shell is not really stable (at least in my case, the curors are often not changed, or completely random others are used).

The cursors file may be different supported formats, the only important thing is their name (should be exactly as described, e.g pencil.png or pencil.jpg)

If for one type, more than one cursor exists, the behaviour is not specified.

The cursors should also point in the tor left corner (example below), otherwise they will be misplaced.
![](https://github.com/nikolatzotchev/chicolli/blob/master/cursors/pencil.png)

They are also scaled, so the original size can be arbitrary.