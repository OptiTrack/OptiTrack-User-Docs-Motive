---
description: >-
  A guide to using GPIO via ActiveIO devices to enable functionality such as
  button-pressing and joystick movement in the OptiTrack Live Link plugin.
---

# GPIO Input (ActiveIO)

## Overview

The OptiTrack Live Link Unreal Engine plugin receives GPIO (General Purpose Input/Output) data from ActiveIO devices as a Live Link subject. A button press or joystick movement on an ActiveIO&#x20;device can then drive actors in Unreal Engine. Examples include toggling a light or steering a vehicle.

## Requirements

* Motive 3.5 or later
* An ActiveIO device with an input connected to its GPIO port, such as an ActiveIO Tag8, claimed in Motive (See [ActiveIO Configuration](https://docs.optitrack.com/activeio/activeio-configuration))
* Unreal Engine 5.8 or later
* OptiTrack Unreal Engine plugin Version 5.8 or later, with the **OptiTrack - Live Link** plugin and the built-in **Live Link** plugin enabled

## Setup

1. **\[Motive] Connect and claim the ActiveIO device.** Follow [ActiveIO Configuration](https://docs.optitrack.com/activeio/activeio-configuration). Confirm that the device appears in the Devices pane and that its GPIO input responds when you press the button. You can verify that your GPIO device is working when opening the Graph Pane in Motive.
2. **\[Motive] Enable GPIO streaming.** In the Streaming settings, turn on **Enable**, set the **Local Interface**, and turn on **GPIO**. Configure the remaining settings as described in Streaming Settings above.
3. **\[UE] Install and enable the plugins.** Follow the Setup steps on the [Unreal Engine: OptiTrack Live Link Plugin](https://docs.optitrack.com/plugins/optitrack-unreal-engine-plugin/unreal-engine-optitrack-live-link-plugin) page.
4. **\[UE] Add an OptiTrack Live Link source.** Open **Window → Virtual Production → Live Link**, add an OptiTrack source, and enter network settings that match Motive's Streaming settings.
5. **\[UE] Confirm the GPIO subject.** A GPIO subject appears in the Live Link pane for each streaming ActiveIO device. Select it and press the button on the device: The channel values update live.

## GPIO Sample Content

The plugin includes two GPIO sample actors and a demo map that runs out of the box: a&#x20;flashlight toggled by a digital GPIO channel and a vehicle driven by GPIO joystick input.

Find them in the Content Browser under Plugins › OptiTrack - Live Link › Blueprints. If the&#x20;folder is not visible, turn on **Show Plugin Content** in the Content Browser settings.

## GPIO Channel Mapping

Each GPIO subject carries one value per channel. Use this mapping when binding channels in\
your own Blueprints.

<table><thead><tr><th width="149">Property</th><th width="161">Description</th><th>Value</th></tr></thead><tbody><tr><td>GPIO 1</td><td>Digital (Button)</td><td>0 = released, 1 = pressed</td></tr><tr><td>GPIO 2</td><td>Digital (Button)</td><td>0 = released, 1 = pressed</td></tr><tr><td>Joystick X</td><td>Analog</td><td>Range, for example: -1.0 to 1.0, 0 at center</td></tr><tr><td>Joystick Y</td><td>Analog</td><td>Range, for example: -1.0 to 1.0, 0 at center</td></tr></tbody></table>

## Using GPIO in Your Own Blueprints

The fastest way to build your own GPIO behavior is to start from a sample.

1. Duplicate the Flashlight or Vehicle sample Blueprint into your project's Content folder.
2. Open its Event Graph. The Live Link evaluation at the start of the graph reads the GPIO channels from the subject each frame.
3. Replace the sample's action with your own, such as opening a door, firing an event, or switching cameras.
4. Set the **Live Link Subject Name** and channel on the new actor, then test with the steps below.

### Verify GPIO Input

1. Connect the ActiveIO device to Motive.
2. Stream the data from Motive with GPIO enabled.
3. Connect to Motive from Unreal Engine with an OptiTrack Live Link source.
4. Open the GPIO demo map, or place the Flashlight sample in your level, and set its Live Link Subject Name.
5. Click Play and press the ActiveIO button.

Expected result: The flashlight turns on or off with each press. Moving the joystick drives the\
Vehicle sample in the mapped direction.
