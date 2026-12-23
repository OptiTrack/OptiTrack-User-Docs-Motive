---
description: >-
  Quick Start Guide, specifications, and additional information about the Wired
  CinePuck.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/GaZwzcsVav6zPBRZpapU/active-components/active-components-hardware/wired-cinepuck
---

# Wired CinePuck

## Overview

The Wired CinePuck is OptiTrack’s purpose-built ActiveIO tracking tool for virtual production and broadcast studios. The Ethernet-connected Wired CinePuck allows extended detection ranges and increased positional precision while eliminating dropped frames caused by external RF noise. Additionally, OptiTrack’s Motive software lets you sensor-fuse the Wired CinePuck’s IMU data with its optical data to provide the highest quality object tracking possible.

* For information on the CinePuck (predecessor to the Wired CinePuck), please visit the [CinePuck](../../active-classic/active-classic-hardware/cinepuck.md) page. &#x20;
* For detailed instructions on how to use the CinePuck for virtual production, please see our [InCamera VFX page](../../virtual-production/unreal-engine-optitrack-incamera-vfx.md).&#x20;

<figure><img src="../../.gitbook/assets/wired-cinepuck-no-diffusers.png" alt="The OptiTrack Wired CinePuck."><figcaption><p>The Wired CinePuck.</p></figcaption></figure>

## Quick Start Guide

### Mount the Wired CinePuck

Attach the Wired CinePuck to the movie camera using either:

* Six threaded holes that measure 1/4 inch and have 20 threads each for standard tripod mounts.
* One threaded hole that measures 3/8 inch and has 16 threads for an ARRI-style anti-twist mount.

<figure><img src="../../.gitbook/assets/Wired Cinepuck Mounts.png" alt="An illustration showing the mounting holes in the OptiTrack Wired CinePuck."><figcaption></figcaption></figure>

### Connect to the Camera Network

Connect the Wired CinePuck to a PoE or PoE+ switch on the camera system network using a shielded Cat 6 or Cat 6a Ethernet cable.&#x20;

<figure><img src="../../.gitbook/assets/Wired CinePuck Ethernet Port.png" alt="An illustration of the Ethernet port on an OptiTrack Wired CinePuck."><figcaption></figcaption></figure>

Once connected, the Wired CinePuck receives power from the switch.

## Wired CinePuck in Motive

When connected to the OptiTrack system, the Wired CinePuck IMU is shown in the [Devices Pane](../../motive-ui-panes/devices-pane.md). Select it to view its properties in the Properties pane.&#x20;

<figure><img src="../../.gitbook/assets/IMU Properties and Devices for Wired CinePuck 1 Not paired (1).png" alt="Devices pane in OptiTrack Motive software with an unpaired Wired CinePuck."><figcaption><p>Devices Pane with an unpaired Wired CinePuck.</p></figcaption></figure>

#### Show Connected LEDs in Properties Pane

If the Wired CinePuck's Marker State in the Properties pane is set to ActiveIO when you start Motive, the number of Connected LEDs appears as 12, which is not accurate. The Wired CinePuck has only 11.

<figure><img src="../../.gitbook/assets/Wired CinePuck Properties 01 Startup 12.png" alt="The number of Connected LEDs for the Wired CinePuck showing as 12 in the Properties pane in OptiTrack Motive software." width="432"><figcaption></figcaption></figure>

To show the correct number of Connected LEDs, click the Marker State pulldown menu and select Synchronized.&#x20;

<figure><img src="../../.gitbook/assets/Wired CinePuck Properties 02 Marker State Pulldown.png" alt="The Marker State pulldown menu for the Wired CinePuck Properties pane." width="432"><figcaption></figcaption></figure>

In Synchronized mode, the number of Connected LEDs changes to show how many are working — in this case, all 11. The Connected LEDs property does not represent the number that are visible by cameras in Motive, but rather how many are working.&#x20;

If the Marker State is set to Synchronized upon startup in Motive, the number of Connected LEDs shown is accurate.

<figure><img src="../../.gitbook/assets/Wired CinePuck Properties 03 Synchronized 11.png" alt="The number of Connected LEDs for the Wired CinePuck in Synchronized mode shows as 11 in Motive software&#x27;s Properties pane for the device." width="432"><figcaption></figcaption></figure>

If you want to switch (or switch back) to ActiveIO Marker State, the number of Connected LEDs remains constant.

<figure><img src="../../.gitbook/assets/Wired CinePuck Properties 04 ActiveIO 11.png" alt="The number of Connected LEDs for the Wired CinePuck in ActiveIO mode shows as 11 in Motive software&#x27;s Properties pane for the device." width="432"><figcaption></figcaption></figure>

For more about the functionality of the Properties pane for ActiveIO devices, see [Properties Pane: ActiveIO BaseStation](https://docs.optitrack.com/motive-ui-panes/properties-pane/properties-pane-activeio-basestation) and [Properties Pane: ActiveIO Devices](https://docs.optitrack.com/motive-ui-panes/properties-pane/properties-pane-activeio-devices).

#### Create Rigid Body

To use a Wired CinePuck in Motive, it must be an asset. Please see the [Builder pane](../../motive-ui-panes/builder-pane.md) page for instructions on creating a [rigid body asset](../../motive-ui-panes/builder-pane.md#rigid-body-create), and the [IMU Sensor Fusion](../../motive/imu-sensor-fusion.md) page for instructions on pairing the IMU.&#x20;

{% hint style="info" %}
Use the [Auto-Configure](../../motive/imu-sensor-fusion.md#auto-configure-active-tag) feature to automatically pair and align a Wired CinePuck to its associated IMU.&#x20;
{% endhint %}

Once the Wired CinePuck rigid body is created, it is available in the [Assets pane](../../motive-ui-panes/assets-pane.md), where you can also select it to view the IMU-related properties in the Sensor Fusion section of the [Properties pane](../../motive-ui-panes/properties-pane/properties-pane-rigid-body.md).&#x20;

<figure><img src="../../.gitbook/assets/Wired CinePuck unpaired with Properties.png" alt="Wired CinePuck in the Assets pane (top) and the Properties pane (bottom)."><figcaption><p>Wired CinePuck in the Assets pane (top) and the Properties pane (bottom).</p></figcaption></figure>

## Install Optional Diffuser Posts

Diffuser Posts are optional accessories that improve the trackability of the Wired CinePuck in situations where the built-in flat markers might become occluded.&#x20;

The Diffuser Post kit includes 1-inch and 2-inch posts, 11 of each, along with a spudger tool for removing the flat markers.&#x20;

<figure><img src="../../.gitbook/assets/wired-cinepuck-mixed-diffusers.png" alt="A Wired CinePuck with a mix of 1-inch and 2-inch Diffuser Posts attached. "><figcaption><p>A Wired CinePuck with a mix of 1-inch and 2-inch Diffuser Posts attached. </p></figcaption></figure>

### Remove the Flat Marker

Markers are held to the Wired CinePuck by magnets. Each flat marker has a small slot next to it, as shown in the image below.&#x20;

<figure><img src="../../.gitbook/assets/wired-cinepuck-flat-diffuser CLOSEUP.png" alt="A flat marker on an OptiTrack Wired CinePuck."><figcaption><p>A flat marker.</p></figcaption></figure>

* Gently insert the corner of the spudger into the slot of the flat marker you wish to remove and pry the marker from the Wired CinePuck casing.&#x20;
* Once the flat marker is removed, place the marker post you wish to attach over the LED until you feel the magnet snap it into place.  &#x20;

<figure><img src="../../.gitbook/assets/Wired CinePuck add diffuser all steps.png" alt="Illustrated instructions for removing a flat marker from the OptiTrack Wired CinePuck and installing a marker on a post."><figcaption></figcaption></figure>

## Product Specifications

### Active Marker LED Specifications

The following specifications apply for active IR LEDs on the Wired CinePuck:

* **Wavelength:** 850 nm IR spectrum
* **Number of LEDs:** 11
* **Output:** Standard
* **Illuminations Synchronized with Camera Exposures:** Yes
* **Optical Detection Distance:**&#x20;
  * Top Diffusers (only): 24m
  * All Diffusers: 18m

### Basic Specs

<details>

<summary>Wired CinePuck Body Dimension</summary>

* Length:  180mm (7.09 inches)
* Width:  125mm (4.92 inches)
* Height:  35.6mm (1.40 inches)

</details>

<details>

<summary>Weight</summary>

* 0.68Kg (1.5 pounds)

</details>

<details>

<summary>Attachment</summary>

There are two methods for mounting the Wired CinePuck:&#x20;

* Six threaded holes that measure 1/4 inch and have 20 threads each for standard tripod mounts
* One threaded hole that measures 3/8 inch and has 16 threads for an ARRI-style anti-twist mount

</details>

<details>

<summary>Power</summary>

* The Wired CinePuck requires 9W of power through a Cat 6 or Cat 6a Ethernet cable attached to a PoE or PoE+ switch.&#x20;
* The device does not include or require a battery.

{% hint style="warning" %}
Use only fully-shielded Cat 6 or Cat 6a cables. Please see the [Ethernet Cabling Requirements](../../hardware/cabling-and-wiring/cabling-and-load-balancing.md#ethernet-cable-requirements) section of the [Cabling and Load Balancing](../../hardware/cabling-and-wiring/cabling-and-load-balancing.md) page for more information on Ethernet cables and network configuration.&#x20;
{% endhint %}

</details>

<details>

<summary>IMU</summary>

* **Type:** Pro

</details>

<details>

<summary>Gyroscope</summary>

**Dynamic Range**

* 500 +/- °/sec

</details>

### Technical Drawing

<figure><img src="../../.gitbook/assets/Wired CinePuck Technical Drawing.png" alt="A technical drawing for the OptiTrack Wired CinePuck"><figcaption></figcaption></figure>
