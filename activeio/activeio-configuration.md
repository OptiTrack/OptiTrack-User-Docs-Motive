---
description: How to setup ActiveIO devices in Motive.
---

# ActiveIO Configuration

## Overview

The OptiTrack ActiveIO product line lets cameras track synchronized, uniquely identifying, powered LED markers, otherwise called **ActiveIO markers**. ActiveIO hardware requires either a wired ActiveIO device (such as a Wired AnchorPuck) or a BaseStation and one or more wireless ActiveIO devices, such as the Tag8, Puck, Wand, or Square.

ActiveIO uses a proprietary, two-way, 2.4GHz, frequency-hopping RF protocol. It’s similar to Wi-Fi and Bluetooth – which is to say, it’s a wireless protocol that uses radio frequency – but it operates independently of these. BaseStations emit RF signals to ActiveIO devices, allowing precise synchronization between camera exposure and illumination of LED markers.

Each ActiveIO marker is uniquely labeled in Motive, providing more stable rigid body tracking because ActiveIO markers will never be mislabeled. With ActiveIO markers, having a unique configuration of marker placements is no longer required for distinguishing multiple rigid bodies.

Each ActiveIO device has dedicated downstream capability and shared bidirectional data flows, which accommodates firmware updates and device configuration. ActiveIO supports multiple synchronized BaseStations to increase network capacity.

To further configure assets that contain ActiveIO Markers and an Inertial Measurement Unit (IMU), please refer to the [IMU Sensor Fusion](https://docs.optitrack.com/motive/imu-sensor-fusion) page.

## Connect to the Camera Network

#### Connect Wired ActiveIO Devices

BaseStations and other wired ActiveIO devices, such as the Wired AnchorPuck, each require a physical connection to the camera network switch through a Cat 6 or Cat 6a Ethernet cable. The switch also provides power to the device.&#x20;

The table below shows the power requirements for each wired ActiveIO device type and the switch type that provides sufficient power to each port. Refer to the [Cabling and Load Balancing](../hardware/cabling-and-wiring/cabling-and-load-balancing.md) page for information on configuring the switch layout to accommodate all the power requirements of the camera network.&#x20;

| ActiveIO Device  | Minimum Switch Requirements |
| ---------------- | --------------------------- |
| BaseStation      | PoE (15W per port)          |
| Wired AnchorPuck | PoE+ (30W per port)         |
| Wired CinePuck   | PoE (15W per port)          |

Once connected, the wired ActiveIO device appears in the [Devices pane](../motive-ui-panes/devices-pane.md) in Motive:

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Base Station.png" alt="A screenshot of an ActiveIO BaseStation in the Devices pane in Motive. "><figcaption></figcaption></figure>

#### Connect Wireless ActiveIO Devices

Wireless ActiveIO devices, such as the Wand, are powered by an an onboard battery and connect to Motive through the BaseStation. These devices do not require a physical connection to or additional power resources from the camera network switches.&#x20;

Make sure the ActiveIO BaseStation is connected and recognized in Motive before attempting to connect wireless ActiveIO devices.&#x20;

{% hint style="success" %}
Wireless ActiveIO devices rely on battery power and are equipped with a standard USB-C port for charging. Make sure each device is fully charged before use.
{% endhint %}

Once the ActiveIO device is charged, power it on with a single button click.&#x20;

{% hint style="info" icon="comment-question" %}
#### Can I use ActiveIO and Active Classic hardware together?

You can use ActiveIO and Active Classic devices in a single instance of Motive, with the ActiveIO devices connected to an ActiveIO BaseStation and the Active Classic devices connected to an Active Classic BaseStation.&#x20;
{% endhint %}

## Claim a Wireless ActiveIO Device

The first time a wireless ActiveIO device is powered up, it advertises to be claimed by an instance of Motive. An LED on the device flashes <mark style="color:purple;">**purple**</mark> to indicate it is in the Advertising state.&#x20;

{% hint style="info" %}
If an LED is not flashing purple, triple click the power button to put the device into Advertising mode. See more about this indicator LED and others on ActiveIO devices in the [ActiveIO Hardware page](https://docs.optitrack.com/activeio/activeio-hardware).
{% endhint %}

The device display in the In Motive's Devices pane in Advertising mode:

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Advertising.png" alt="A screenshot of the Active Tags section of the Motive Devices pane, showing two ActiveIO Pucks that are both in the Advertising State. "><figcaption></figcaption></figure>

To Claim a device, right click it in the Devices pane and select Claim.

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Claim a Device.png" alt="A screenshot of the Active Tags section of the Motive Devices pane, showing two ActiveIO Pucks that are both in the Advertising State. The second ActiveIO Puck is shows the right click context menu with Claim selected. "><figcaption></figcaption></figure>

The device state changes to **Claiming** while Motive connects:&#x20;

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Claim a Device In Progress.png" alt="A screenshot of the Active Tags section of the Motive Devices pane, showing two ActiveIO Pucks, one in the Advertising State and the other in the Claiming state. "><figcaption></figcaption></figure>

The state changes to **Claimed** once the connection is complete.&#x20;

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Claim device successful.png" alt="A screenshot of the Active Tags section of the Motive Devices pane, showing two ActiveIO Pucks, one in the Advertising State and the other in the Claimed state. "><figcaption></figcaption></figure>

{% hint style="success" %}
Once a device is Claimed, it stays connected to that instance of Motive. You need to go through the Claiming process again only if you wish to move the device to a different instance of Motive, or if you have reset your Motive profile.&#x20;
{% endhint %}

#### ActiveIO Firmware Updates

The Claiming process checks the firmware on the device and updates it if needed. When this occurs, the State in the Devices pane changes to **Updating...**&#x20;

<figure><img src="../.gitbook/assets/Devices Pane - ActiveIO Firmware Update.png" alt="A screenshot of the Active Tags section of the Motive Devices pane, showing two ActiveIO Pucks, one in the Advertising State and the other in the Updating...state. "><figcaption></figcaption></figure>

The device visually indicates that it’s going through a firmware update with rainbow flashing LEDs.

## Device Configuration

Once the device is claimed in Motive and the firmware is updated, it should be available and ready for use without requiring additional configuration. The following are device properties you might need or wish to change before using the device in a capture.&#x20;

<figure><img src="../.gitbook/assets/Properties - ActiveIO Standard General.png" alt="A screenshot of the General properties for an ActiveIO device. "><figcaption><p>General Properties for an ActiveIO device.</p></figcaption></figure>

### Pattern Groups

Each device is automatically assigned a **Pattern Group** when it connects to Motive. The Pattern Group controls which grouping of ActiveIO ID values are assigned to the device. In other words, the Pattern Group assigns the ID values that the associated markers will show.

Each Pattern Group consists of 8 ActiveIO ID values. Devices with 8 or fewer markers consume 1 Pattern Group, while devices with more than 8 consume 2 Pattern Groups.&#x20;

{% hint style="info" icon="comment-question" %}
#### What if I have ActiveIO as well as Active Classic hardware in my volume?

Pattern groups are the same for ActiveIO and Active Classic. Make sure you know which pattern groups are assigned to your Active Classic devices, and assign alternate pattern groups to the ActiveIO devices. Use the Auto-Pattern button to ensure the best configuration.&#x20;
{% endhint %}

#### Auto-Pattern

The **Auto-Pattern** button <img src="../.gitbook/assets/Devices Pane - ActiveIO Auto Patterm button (1).png" alt="A screenshot of the Auto-Pattern button from the Motive Devices pane, Active Tag section. " data-size="line"> in the Devices pane resets the patterns for the claimed ActiveIO devices. Click this to have Motive reset the pattern groups to ensure there are no conflicts.&#x20;

### Marker Types

{% embed url="https://youtu.be/ojlw1blh3eE?si=8JMb8GIqWv2qVSuD" %}

Motion capture systems use different marker types to track the position and orientation of an object in space. There are two main types of markers: passive and active.&#x20;

[Passive markers](../motive/markers.md#retroreflective-markers) do not emit any light. These markers have a retroreflective coating that appears  bright white in infrared (IR) light. When passive markers are used in motion capture, the cameras require an IR ring light, which sends IR light that bounces from the marker back to the camera to be recorded.&#x20;

[Active markers](../motive/markers.md#active-markers) are equipped with powered LEDs that emit light, eliminating the need for the IR ring light on the camera. There are 3 types:&#x20;

* **Continuous** active markers have an LED light that is always illuminated, with no pulsing of the light.&#x20;
* **Synchronized** active markers (or synced) have LEDs that strobe in sync with the exposure of the cameras. Synchronized LEDs do not include patterns, and in Motive they appear the same way a passive marker might.
* **ActiveIO markers** use powered LEDs that are synchronized with the camera system to blink to a unique pattern, which is set by the [Pattern Group](activeio-configuration.md#pattern-groups) or groups assigned to the device. Bidirectional radio communication between the ActiveIO device and Motive lets users easily update the device's configuration without separate software or the need to remove it from the capture volume.&#x20;

<figure><img src="../.gitbook/assets/ActiveIO-MarkerTypes.png" alt="An illustration of ActiveIO Marker types and how they transmit light to the Motion Capture cameras: Passive Retroreflective Markers, where light travels both ways; Continuous and Synchronized Markers, where light travels one way; and ActiveIO Markers, where light travels one way (IO Blinking) along with bidirectional IO Radio Communication. "><figcaption><p>Light and data transmission between cameras and various marker types.</p></figcaption></figure>

Please see the [Markers](../motive/markers.md) page for more information about marker types.&#x20;

#### Marker State

ActiveIO devices include the ability to change how the LED markers transmit data through the **Marker State** property. Use the dropdown menu to select one of the following options:

* **Off:** Marker LEDs so not illuminate. The device still appears in the Devices pane, but it doesn't show up in the 3D Viewport or the Cameras View.&#x20;
* **Synchronized:** Marker LEDs are synchronized to strobe with the camera system without using a unique pattern. These markers appear similar to passive markers in Motive.&#x20;
* **ActiveIO:** Marker LEDs are synchronized with the camera system to blink in a unique pattern.&#x20;

<figure><img src="../.gitbook/assets/ActiveIO Marker State Property.png" alt="A screenshot of the General ActiveIO properties, with the dropdown list for Marker State open; the list shows the following options: Off; Synchronized; and ActiveIO (which is selected). "><figcaption></figcaption></figure>

### IMU Data

ActiveIO devices generally contain an Inertial Measurement Unit (IMU). The IMU provides rotation data and better tracking for the Rigid Body when the IMU sensor data is fused with the device. For more information, please see the [IMU Sensor Fusion](../motive/imu-sensor-fusion.md) page.

#### Quality of Service

This property determines the number of attempts that will be made to send the IMU and/or GPIO data from the tag to the BaseStation or Motive. A higher number consumes more bandwidth but might improve the reliability of radio transmissions in environments where RF data is not reliable.

## Battery and Signal Strength

The Devices pane includes graphic indicators to show the battery level and signal strength for each ActiveIO device. These can be used to diagnose issues with tracking, and they can prevent other issues before they happen, such as running out of battery.

<figure><img src="../.gitbook/assets/ActiveIO Battery Strength.png" alt="A screenshot of the Motive Devices pane with an Active Tag selected, and the Battery level displayed."><figcaption></figcaption></figure>
