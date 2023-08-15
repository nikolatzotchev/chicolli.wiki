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
