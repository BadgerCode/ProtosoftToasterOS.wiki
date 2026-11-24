# Configuring

## Configuration Editor
Consider using the [Toaster Oven](https://toaster.badgercode.co.uk/) to easily configure your protogen!


## Config files

- The configuration can be found in `ToasterOS/Config.h`
  - This file includes configuration for the face LEDs, the side lights, boop sensor and more.
- The faces can be foudn in `ToasterOS/Protogen_Faces.h`

There are some examples below for different setups.

<br>

### Debugging issues with the face config

If the face isn't rendering properly, there are some steps you can take

1. In `ToasterOS/Config.h`, set `DEBUG_MODE` to 3
    - This will render 7s to every LED panel
2. If one of the panels is displaying the 7 the wrong way or upside down, update the config
    - In `ToasterOS/Config.h` under `FaceConfig`
    - Find the right panel (see the diagrams above)
    - If the 7 is facing the wrong way, change the `FlipX` value
    - If the 7 is upside down, change the `FlipY` value
3. In `ToasterOS/Config.h`, set `DEBUG_MODE` back to 0
4. If the face still looks wrong, check that you have added the panels to the config in the right order
    - They should be added in the same order they are wired

<br><br>

# Example: Single connection for all LED panels

![panels_diagram](./Images/panels_diagram_onecon.png)

```cpp
FaceConfig::FaceConfig() {
  NumConnections = 1;

  Connections = new FaceLEDConnection[NumConnections]{
    {
      // Pin configuration
      .PIN_DataIn = 11,
      .PIN_CS = 9,
      .PIN_CLK = 13,

      // Define the order of the panels
      .NumPanels = 14,
      .Panels = {
        // Start: Right mouth back
        { .PanelType = PANEL_RIGHT_MOUTH_BACK, UpsideDown = false },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_BACK, UpsideDown = false },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_FRONT, UpsideDown = false },
        { .PanelType = PANEL_RIGHT_MOUTH_FRONT, UpsideDown = false },

        // -> Left mouth front
        { .PanelType = PANEL_LEFT_MOUTH_FRONT, UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_MID_FRONT, UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_MID_BACK, UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_BACK, UpsideDown = false },

        // -> Left eye back
        { .PanelType = PANEL_LEFT_EYE_BACK, UpsideDown = false },
        { .PanelType = PANEL_LEFT_EYE_FRONT, UpsideDown = false },

        // -> Left nose
        { .PanelType = PANEL_LEFT_NOSE, UpsideDown = false },

        // -> Right nose
        { .PanelType = PANEL_RIGHT_NOSE, UpsideDown = false },

        // -> Right eye front
        { .PanelType = PANEL_RIGHT_EYE_FRONT, UpsideDown = false },
        { .PanelType = PANEL_RIGHT_EYE_BACK, UpsideDown = false },
      },
    }
  };
}
```

<br><br><br>

# Example: Separate left and right side connections

![panels_diagram](./Images/panels_diagram_twocon.png)


```cpp
FaceConfig::FaceConfig() {
  // Separate left and right connection
  NumConnections = 2;

  Connections = new FaceLEDConnection[NumConnections]{
    {
      // Pin configuration
      .PIN_DataIn = 3,
      .PIN_CS = 4,
      .PIN_CLK = 5,

      // Define the order of the panels
      .NumPanels = 7,
      .Panels = new PanelConfig[7]{
        // Start: mouth back
        { .PanelType = PANEL_RIGHT_MOUTH_BACK, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_BACK, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_FRONT, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_MOUTH_FRONT, .UpsideDown = true },
        // -> nose
        { .PanelType = PANEL_RIGHT_NOSE, .UpsideDown = false },
        // -> eye front
        { .PanelType = PANEL_RIGHT_EYE_FRONT, .UpsideDown = false },
        { .PanelType = PANEL_RIGHT_EYE_BACK, .UpsideDown = false },
      },
    },
    {
      // Pin configuration
      .PIN_DataIn = 6,
      .PIN_CS = 7,
      .PIN_CLK = 8,
      // Define the order of the panels
      .NumPanels = 7,
      .Panels = new PanelConfig[7]{
        // Start: mouth back
        { .PanelType = PANEL_LEFT_MOUTH_BACK, .UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_MID_BACK, .UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_MID_FRONT, .UpsideDown = false },
        { .PanelType = PANEL_LEFT_MOUTH_FRONT, .UpsideDown = false },
        // -> nose
        { .PanelType = PANEL_LEFT_NOSE, .UpsideDown = true },
        // -> eye front
        { .PanelType = PANEL_LEFT_EYE_FRONT, .UpsideDown = true },
        { .PanelType = PANEL_LEFT_EYE_BACK, .UpsideDown = true },
      },
    }
  };
}
```

<br><br><br>


# Example Single connection, single nose panel, shorter mouth panels
```cpp
FaceConfig::FaceConfig() {
  // Separate left and right connection
  NumConnections = 1;

  Connections = new FaceLEDConnection[NumConnections]{
    {
      // Pin configuration
      .PIN_DataIn = 12,
      .PIN_CS = 11,
      .PIN_CLK = 10,

      // Define the order of the panels
      .NumPanels = 11,
      .Panels = new PanelConfig[11]{
        // Start Right eye back
        { .PanelType = PANEL_RIGHT_EYE_BACK, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_EYE_FRONT, .UpsideDown = true },

        // -> Right mouth back
        { .PanelType = PANEL_RIGHT_MOUTH_BACK, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_BACK, .UpsideDown = true },
        { .PanelType = PANEL_RIGHT_MOUTH_MID_FRONT, .UpsideDown = true },

        // -> Nose
        { .PanelType = PANEL_SINGLE_NOSE, .UpsideDown = true },

        // -> Left mouth front
        { .PanelType = PANEL_LEFT_MOUTH_MID_FRONT, .UpsideDown = true },
        { .PanelType = PANEL_LEFT_MOUTH_MID_BACK, .UpsideDown = true },
        { .PanelType = PANEL_LEFT_MOUTH_BACK, .UpsideDown = true },

        // // -> Left eye back
        { .PanelType = PANEL_LEFT_EYE_FRONT, .UpsideDown = true },
        { .PanelType = PANEL_LEFT_EYE_BACK, .UpsideDown = true },

        // Example empty panel
        // { .PanelType = -1, .UpsideDown = false },
      },
    }
  };
}
```
