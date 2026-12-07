# OBS Image Mask Pack - Setup Guide

Follow these simple steps to set up your image masks in OBS.

## Setup

1. Create your **Main Scene**. Add your camera as the very bottom source in the scene.

2. Create a **new scene**. Add `Game Capture → Clone Hero`.

3. Go back to your **Main Scene** and add your new scene as a source.
   - Right-click the scene source and select **Filters**.
   - Click **Add Filter → Image Mask/Blend**.

## Filter Settings

Set the following options:

- **Type:** Alpha Mask (Color Channel)
- **Path:** `Highway.png` (replace `Highway` with the mask you want to use)
- **Color:** `#ffffff`
- **Opacity:** `1.00`

4. Repeat steps 2–3 for every mask image in the pack.

5. Arrange your scenes and sources however you'd like to make your stream look pretty!

## Optional: TikTok Streaming

Want to stream vertically to TikTok?

Install my vertical source plugin, **usercanvas**, to create a vertical layout and set up a TikTok virtual camera.

GitHub: https://github.com/iamjrmh/usercanvas

You can arrange your sources separately for vertical streaming instead of being limited to your regular Twitch/YouTube layout.

---

That's it! Have fun streaming!