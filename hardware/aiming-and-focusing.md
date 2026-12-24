---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/GaZwzcsVav6zPBRZpapU/hardware/aiming-and-focusing
---

# Aiming and Focusing

To ensure that every camera in a mocap system takes full advantage of its capability, you need to focus and aim each one at the target tracking volume. This page includes detailed instructions on how to adjust the focus and aim of each camera for an optimal motion capture. OptiTrack cameras are focused at infinity by default, which is generally sufficient for common tracking applications. However, we recommend users double-check the camera view and make sure the captured images are focused when setting up the system. Obtaining the best quality image is important because 3D data is derived from the captured images.

## General Steps

{% embed url="https://www.youtube.com/watch?t=94s&v=aK1cpr6ShPE" %}

1. Make sure that the [camera placement](camera-placement.md) is appropriate for your application.
2. Choose a camera to adjust the aim and focus.
3. Set the camera to the raw grayscale video mode (in Motive) and increase the camera exposure to capture the brightest image. (These steps are accomplished by the [Aim Assist Button](aiming-and-focusing.md) on featured cameras.)
4. Place one or more reflective markers in the tracking volume.
5. Carefully adjust the camera angle while monitoring the Camera Preview so that the desired capture volume is included within the camera coverage.
6. Within the [Camera Preview](../motive-ui-panes/viewport.md) in Motive, zoom in on one of the markers so that it fills the frame.
7. Adjust the focus (see detailed instructions below) so that the captured image is resolved as clearly as possible.
8. Repeat above steps for other cameras in the system.

## Aim Assist Button

Adjusting aim with a single person can be difficult because the user must travel back and forth between the camera and the host PC to adjust the camera angle and monitor the 2D view at the same time. OptiTrack cameras featuring the Aim Assist button (Prime series and Flex 13) make this aiming process easier. With one button-click, the user can set the camera to grayscale mode and the exposure value to its optimal setting for adjusting both aim and focus. Fit the capture volume within the vertical and horizontal range shown by the virtual crosshairs that appear when Aim Assist mode is on. With this feature, a single user no longer needs to return to the host PC to choose cameras and change their settings. Settings for Aim Assist buttons are available from [Application Settings](../motive-ui-panes/settings/) pane.

## Adjusting Aiming

![Cameras — shows only one side — aimed to cover the main target volume.](<../.gitbook/assets/image (279).png>)

After placing all cameras at correct locations, you need to properly aim them to fully utilize their capture coverage. In general, all cameras need to be aimed at the target capture volume where markers will be tracked. While cameras are still attached to the mounting structure, carefully adjust the camera clamp so that the camera field of view (FOV) is directed at the capture region. Refer to 2D camera views from the [Camera Preview](../motive-ui-panes/viewport.md) pane to ensure that each camera view covers the desired capture region.

![Grayscale camera view.](<../.gitbook/assets/image (654).png>)

## Adjusting Focus

All OptiTrack cameras (except the Duo 3 and Trio 3 tracking bars) can be refocused to optimize image clarity at any distance within the tracking range. Change the camera mode to raw grayscale and adjust the camera setting, increase exposure and LED setting, to capture the brightest image. Zoom onto one of the reflective markers in the capture volume and check the clarity of the image. Then adjust the camera focus and find the point where the marker image is best resolved. The following images show some examples.

{% hint style="info" %}
**Auto-zoom using Aim Assist button**

Double-click on the aim assist button to have the software automatically zoom in on a single marker near the center of the camera view. This makes the focusing process easier to accomplish for a single person.
{% endhint %}

![Out of focus](<../.gitbook/assets/image (660).png>) ![Moderately focused](<../.gitbook/assets/image (492) (1).png>) ![In focus](<../.gitbook/assets/image (284).png>)

### How to Change Focus

The descriptions and images in the tabs below cover (left to right) the Primex 41 and PrimeX 22; the PrimeX 120 and PrimeX 260; the Prime 17W and Prime 41; the PrimeX 13 and 13W, and the Prime 13 and 13W; and the SlimX 13. They cover camera focus as well as f-stop, where applicable. (Learn more about [f-stop, aiming and focusing here](../quick-start-guides/quick-start-guide-precision-capture.md#focus-and-aiming).)

{% tabs %}
{% tab title="PrimeX 41 and 22" %}
**PrimeX 41 and PrimeX 22**

For PrimeX 41 and 22 models, camera focus can be adjusted by rotating the focus ring on the lens body, which can be accessed at the center of the camera. The front ring on the lens changes the focus of the camera, and the rear ring adjusts the f-stop of the lens. While setting the f-stop low to have the aperture at its maximum size captures the brightest image, increasing f-stop for a smaller aperture gains a larger depth of field. (Learn more about [f-stop, aiming and focusing here](../quick-start-guides/quick-start-guide-precision-capture.md#focus-and-aiming).) Carefully rotate the focus ring while monitoring the 2D grayscale camera view for image clarity. Once the focus and f-stop have been optimized on the lens, they should be locked down by tightening the set screws. In default configuration, PrimeX 41 cameras are equipped with 12mm F#1.8 lens, and the PrimeX 22 cameras are equipped with 6.8mm F#1.6 lens.

<figure><img src="../.gitbook/assets/PrimeX 41 PrimeX 22 Focus Fstop.jpg" alt="Side views of the PrimeX 41 and PrimeX 22 with focus rings and f-stop adjusters labeled"><figcaption><p>Focus ring and f-stop adjuster locations for the PrimeX 41 (left) and PrimeX 22 (right)</p></figcaption></figure>
{% endtab %}

{% tab title="PrimeX 120 and 260" %}
For PrimeX 120 and 260 models, camera focus is adjusted by rotating the focus ring on the lens body, which can be accessed at the center of the camera. The front ring on the lens changes the focus of the camera, and the rear ring adjusts the f-stop of the lens. While setting the f-stop low to have the aperture at its maximum size captures the brightest image, increasing f-stop for a smaller aperture gains a larger depth of field. (Learn more about [f-stop, aiming and focusing here](../quick-start-guides/quick-start-guide-precision-capture.md#focus-and-aiming).) Carefully rotate the focus ring while monitoring the 2D grayscale camera view for image clarity. Once the focus and f-stop have been optimized on the lens, they should be locked down by tightening the set screws.

<figure><img src="../.gitbook/assets/PrimeX 120 PrimeX 260 Focus Fstop.jpg" alt="Side views of the PrimeX 120 and PrimeX 260 with focus rings and f-stop adjusters labeled"><figcaption><p>Focus ring and f-stop adjuster locations for the PrimeX 120 (left) and PrimeX 260 (right)</p></figcaption></figure>
{% endtab %}

{% tab title="Prime 17W and 41" %}
**Prime 17W and Prime 41\***

For Prime 17W and 41 models, camera focus can be adjusted by rotating the focus ring on the lens body, which can be accessed at the center of the camera. The front ring on the Prime 41 lens changes the focus of the camera, while the rear ring on the Prime 17W adjusts its focus. While setting the f-stop low to have the aperture at its maximum size captures the brightest image, increasing f-stop for a smaller aperture gains a larger depth of field. (Learn more about [f-stop, aiming and focusing here](../quick-start-guides/quick-start-guide-precision-capture.md#focus-and-aiming).) For the Prime 41, the aperture ring is located at the rear of the lens body, where the Prime 17W aperture ring is located at the front. Carefully rotate the focus ring while monitoring the 2D grayscale camera view for image clarity. Align the mark with the infinity symbol when setting the focus back to infinity. Once the focus and f-stop have been optimized, they should be locked down by tightening the set screws.

**\*Legacy camera models**

![](<../.gitbook/assets/image (657).png>)
{% endtab %}

{% tab title="PrimeX 13 and 13W" %}
**PrimeX 13 and PrimeX 13W, and Prime 13\* and 13W\***

PrimeX 13 and PrimeX 13W use M12 lenses and cameras can be focused using custom focus tools to rotate the lens body. Focusing tools can be purchased on [OptiTrack’s Lens Accessories page](http://www.optitrack.com/products/lens-accessories-filters/), and they clip onto the camera lens and rotates it without opening the camera housing. It could be beneficial to lower the LED illumination to minimize reflections from the adjusting hand.

\*Legacy camera models

![Focus tool for PrimeX 13.](<../.gitbook/assets/image (634).png>) ![Focus tool for Prime 13W.](<../.gitbook/assets/image (496).png>)
{% endtab %}

{% tab title="SlimX 13" %}
**Slim Series**

SlimX 13 cameras also feature M12 lenses. The camera focus can be easily adjusted by rotating the lens without the need to remove the housing. Slim cameras support multiple lens types, including third-party lenses, so focus techniques vary. Refer to the lens type to determine how to proceed. (In general, M12 lenses are focused by rotating the lens body, while C and CS lenses are focused by rotating the focus ring).
{% endtab %}
{% endtabs %}
