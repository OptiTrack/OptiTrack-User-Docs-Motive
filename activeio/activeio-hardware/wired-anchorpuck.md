---
description: >-
  Quick Start Guide, specifications, and additional information for the Wired
  AnchorPuck.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/GaZwzcsVav6zPBRZpapU/active-components/active-components-hardware/wired-anchorpuck
---

# Wired AnchorPuck

## Overview

The Wired AnchorPuck is OptiTrack’s purpose-built ActiveIO tracking tool for virtual production, studios, and stages.&#x20;

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Dual View.jpg" alt="Closeup and longer-range views of the Wired AnchorPuck with marker cables extended. "><figcaption></figcaption></figure>

#### Power

The Wired Anchor Puck is powered and connected to the camera system through a PoE/PoE+ switch, and it's able to use higher-powered LEDs than a battery-operated Puck. Without a battery to charge, the Wired AnchorPuck is a set-it-and-forget-it device.

#### Origin

With a maximum of 12 extended markers that can be attached and placed at specific, non-changing points of reference, the Wired AnchorPuck is good for [setting origin](../../motive-ui-panes/builder-pane.md#align-to-origin) in your capture volume. It can also be used to make a large rigid body that does not move, such as a screen or large display.

#### Ease of Use

You can change the Wired AnchorPuck’s settings directly within Motive software. This lets you quickly reconfigure the Wired AnchorPuck in place whenever needed.&#x20;

## Quick Start Guide

### Requirements

Motive 3.5 or later.

Ethernet/PoE+ port or switch.

Cat 6a Ethernet cable.

### Setup

The Wired AnchorPuck needs no assembly before use.

### Mount the Wired AnchorPuck

The Wired AnchorPuck has five mounting options to accommodate different environments and mounting surfaces.&#x20;

{% tabs %}
{% tab title="Flat Strap  Mount" %}
The Flat Strap mount has 2 hook-and-loop straps that wrap around a flat surface to which the Wired AnchorPuck is mounted.&#x20;

* Insert the Wired AnchorPuck into the mounting panel and secure it using the 4 locking knobs. &#x20;
* Wrap the straps around the surface, pulling each strap through its loop until secured.

<figure><img src="../../.gitbook/assets/Flat Strap Mount CROPPED.png" alt="OptiTrack Wired AnchorPuck Flat Strap Mounting Hardware"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Pipe Strap Mount" %}
The Pipe Strap mount has 2 hook-and-loop straps that wrap around a cylindrical surface as wide as 3 feet in diameter, such as a pipe or speed rail.&#x20;

* Insert the Wired AnchorPuck into the mounting panel and secure it using the 4 locking knobs. &#x20;
* Position the mount with the pipe grip against the pipe.&#x20;
* Wrap the straps around the pipe, pulling each strap through its loop until secured.

<figure><img src="../../.gitbook/assets/Pipe Strap Mount.png" alt="OptiTrack Wired AnchorPuck Pipe Strap Mounting Hardware"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="¼-20 Mount" %}
The 1/4-20 mount attaches the Wired AnchorPuck to a 1/4-20 standard tripod mount.

* Insert the Wired AnchorPuck into the mounting panel and secure it using the 4 locking knobs. &#x20;
* Attach the mount to the tripod.

<figure><img src="../../.gitbook/assets/1 quarter 20 Mount.png" alt="OptiTrack Wired AnchorPuck 1/4-20 Mounting Hardware"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Bolt Mount" %}
The Bolt mount attaches the Wired AnchorPuck to a surface using as many as 5 M5 bolts.

* Insert the Wired AnchorPuck into the mounting panel and secure it using the 4 locking knobs. &#x20;
* Attach the mount to the surface using M5 bolts.

<figure><img src="../../.gitbook/assets/Bolt Mount.png" alt="OptiTrack Wired AnchorPuck Bolt Mounting Hardware"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="ARRI Mount" %}
The ARRI mount attaches the Wired AnchorPuck to a surfacing using an anodized aluminum ARRI interface.

* Insert the Wired AnchorPuck into the mounting panel and secure it using the 4 locking knobs. &#x20;
* Attach the mount to the tripod using a single ARRI connector.

<figure><img src="../../.gitbook/assets/ARRI Mount.png" alt="OptiTrack Wired AnchorPuck ARRI Mounting Hardware"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

### Attach the LED Cables

Attach the LED cables (which are sold as optional accessories) to the ports on either side of the Wired AnchorPuck. At least 1 LED cable is required. As many as 12 can be attached.&#x20;

LED cables come in various lengths that can be extended with the optional Extension Cables as needed.&#x20;

{% hint style="info" %}
In some instances, you might find it more efficient to attach the LEDs prior to mounting the Wired AnchorPuck, to ensure that all LED cables can reach the proposed location.  &#x20;
{% endhint %}

### Connect to the Camera Network

Connect the Wired AnchorPuck to a PoE/PoE+ switch on the camera system network using a shielded Cat 6 or Cat 6a Ethernet cable. The latter is highly recommended.

## Wired AnchorPuck in Motive

When connected to the OptiTrack system, the Wired AnchorPuck appears in the [Devices pane](../../motive-ui-panes/devices-pane.md). Select it to view its properties in the Properties pane.&#x20;

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Devices Properties Pane Highlight.jpg" alt="Wired AnchorPuck in OptiTrack Motive software Devices Pane and its properties in the Properties Pane"><figcaption></figcaption></figure>

In a calibrated volume, markers attached to the Wired AnchorPuck automatically appear in the Perspective pane in Motive.

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Perspective Pane 3 Markers.jpg" alt="Three markers attached to the Wired AnchorPuck showing in Motive software&#x27;s Perspective Pane."><figcaption></figcaption></figure>

#### Show Connected LEDs in Properties Pane

When you start Motive, if the Wired AnchorPuck is in Synchronized mode, the Properties pane accurately shows the number of LEDs that are connected between 1 and 12. If the device is in ActiveIO mode or set to Off, however, the number appears by default as 12.&#x20;

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Properties 01b Startup 12 ActiveIO.jpg" alt="The number of Connected LEDs for the Wired AnchorPuck in ActiveIO mode showing as 12 in the Properties pane in OptiTrack Motive software."><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Properties 01c Startup 12 Off.jpg" alt="The number of Connected LEDs for the Wired AnchorPuck, set to Off, showing as 12 in the Properties pane in OptiTrack Motive software."><figcaption></figcaption></figure>

If you have fewer than 12 LEDs connected, to show the correct number of LEDs, switch to Synchronized mode and back. To do so, click the Marker State pulldown menu and select Synchronized.&#x20;

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Properties 02 Marker State Pulldown.jpg" alt="The Marker State pulldown menu for the Wired AnchorPuck Properties pane."><figcaption></figcaption></figure>

You'll see the number of Connected LEDs change to show how many are connected — in this case, 3. If you add or remove LEDs while the device is in Synchronized mode, the number displayed changes in real time with your actions.&#x20;

<figure><img src="../../.gitbook/assets/Wired AnchorPUck Properties 03 Synchronized 3.jpg" alt="The number of Connected LEDs for the Wired AnchorPuck in Synchronized mode shows as 3 in Motive software&#x27;s Properties pane for the device."><figcaption></figcaption></figure>

When you return the device to ActiveIO mode or Off, the number of Connected LEDs remains constant. It does not change if you add or remove LEDs. If you add or remove LEDs and want an accurate count (which is 6 in the example below), change to Synchronized mode and then back to ActiveIO.

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Properties 04b ActiveIO 6.jpg" alt="The number of Connected LEDs for the Wired AnchorPuck in ActiveIO mode shows as 3 in Motive software&#x27;s Properties pane for the device."><figcaption></figcaption></figure>

For more about the functionality of the Properties pane for ActiveIO devices, see [Properties Pane: ActiveIO BaseStation](https://docs.optitrack.com/motive-ui-panes/properties-pane/properties-pane-activeio-basestation) and [Properties Pane: ActiveIO Devices](https://docs.optitrack.com/motive-ui-panes/properties-pane/properties-pane-activeio-devices).

#### Whether to Create Rigid Body

Whether to make some or all of the LEDs in a Wired AnchorPuck into a Rigid Body depends on your intended use. If you're using it for continuous calibration or to define or verify the volume's origin, the LEDs can appear in Motive as they are. If you want Motive to track the position and orientation of a large structure such as an LED wall or screen, you can attach as many LEDs as you need (we recommend at least 3 or 4) to that structure then create a Rigid Body from those LEDs. Please see the [Builder pane](../../motive-ui-panes/builder-pane.md) page for instructions on creating a [rigid body asset](../../motive-ui-panes/builder-pane.md#rigid-body-create).&#x20;

Once the Wired AnchorPuck Rigid Body is created, it is available in the [Assets pane](../../motive-ui-panes/assets-pane.md), and its properties are available in the Properties pane.

<figure><img src="../../.gitbook/assets/Wired AnchorPuck Devices Properties Rigid Body.jpg" alt="Wired AnchorPuck in the Assets pane (top) and the Properties pane (bottom)."><figcaption></figcaption></figure>

## Product Specifications

### Technical Drawings

{% tabs %}
{% tab title="Wired AnchorPuck" %}
<figure><img src="../../.gitbook/assets/Wired AnchorPuck Technical Drawing.png" alt="OptiTrack Wired AnchorPuck Technical Drawing"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="LED Cables" %}
<figure><img src="../../.gitbook/assets/Wired AnchorPuck LED Cables Technical Drawing.png" alt="OptiTrack Wired AnchorPuck LED Cables Technical Drawing"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Extension Cables" %}
<figure><img src="../../.gitbook/assets/Wired AnchorPuck Extension Cables Technical Drawing.png" alt="OptiTrack Wired AnchorPuck Extension Cables Technical Drawing"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

### Status LEDs

* **Solid Green:** Initialization phase 1 (device has power).
* **Solid Yellow:** Initialization phase 2 (firmware is running).
* **Slow-Blink Green:** Initialization phase 3 (switch communication established, awaiting IP address).
* **One-Second Blink Yellow:** Initialization phase 4 (in the process of synchronizing).
* **One-Second Blink Green:** The device is synchronized with the camera group.&#x20;
* **Alternating Yellow:** Firmware is updating.
* **Solid Blue:** The device is hibernating.
* **One-Second Blink Red:** Error.

### Active Marker LED Specifications

The following specifications apply for active IR LEDs on the Wired AnchorPuck:

* 850 nm IR spectrum
* 12 LEDs
* LED Output High
* Illuminations synchronized with camera exposures
* Optical Detection Distance: 60m as tested with a PrimeX 41 camera. Note that this can vary based on application.&#x20;

### Basic Specs

<details>

<summary>Wired AnchorPuck Body Dimension</summary>

* Length:  173mm (6.81 inches)
* Width:  114.5mm (4.51 inches)
* Height:  36mm (1.42 inches)

</details>

<details>

<summary>Weight</summary>

* 0.5Kg (1.11 pound)

</details>

<details>

<summary>Attachment</summary>

The Wired AnchorPuck has 5 optional mounting accessories, to accommodate various methods and surfaces. &#x20;

* Flat Strap Mount
* Pipe Strap Mount
* ¼-20 Mount
* Bolt Mount
* ARRI Mount

Please see the section [Mount the Wired AnchorPuck](wired-anchorpuck.md#mount-the-wired-anchorpuck), above, for more information, including technical diagrams for each mount.&#x20;

</details>

<details>

<summary>Power</summary>

* The Wired AnchorPuck requires 22W of power through a Cat 6 or Cat 6a Ethernet cable attached to a PoE/PoE+ switch.&#x20;
* The device does not use a battery for power.

{% hint style="warning" %}
Use only fully shielded Cat 6 or Cat 6a cables. Please see the [Ethernet Cabling Requirements](../../hardware/cabling-and-wiring/cabling-and-load-balancing.md#ethernet-cable-requirements) section of the [Cabling and Load Balancing](../../hardware/cabling-and-wiring/cabling-and-load-balancing.md) page for more information on Ethernet cables and network configuration.&#x20;
{% endhint %}

</details>

<details>

<summary>IMU</summary>

* None

</details>

<details>

<summary>Gyroscope</summary>

* None

</details>
