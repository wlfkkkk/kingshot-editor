# Changelog

## 1.2

- New: **🖼 Add image**. Put a picture, logo, sticker or GIF on top of the video (or drop image files on the window).
- Each picture gets a block on an **Image track**. Drag its ends to choose when it shows, drag it up or down to move it to another track (higher tracks are on top). More Image tracks appear as you add pictures.
- New: **🔤 Add text**. Type text, pick its colour, optionally a dark box behind it. It lives on the Image tracks like a picture.
- New: **✂ Cut out** button under the video (next to Play). Select a part on the Video track, click it, and that part is removed, also from the middle of the video.
- Image tracks only show while they're in use. Right-click an Image track to remove it.
- New: **several videos at once**. Pick several in 📂 Open video (Ctrl or Shift click) and they are joined one after another, in name order, into one video to edit. Clips recorded with the same settings are joined without re-encoding, so there is no quality loss.
- New: **➕ Add video** (or drop video files on the window while a video is open). Each added video goes on its own new Layer track, on top of the main video. Drag it on the preview to place and resize it (or "Fill the frame"), drag the ends of its bar to trim it and choose when it shows, and set its volume. Its sound is mixed in. The main video is never replaced. If you use 📂 Open video or drop a file while a video is open, you are asked first: add on a new layer (on top), add after the current video (full size), or replace.
- Layers can be dragged **past the end of the main video**: the project gets longer, shows black with the layers after the main video, and the export includes it.
- Image tracks are now called **Layers**.
- Drag the picture on the preview to place it, drag its corners to resize. The side panel has Size and Opacity.

## 1.1

- New: **⚙ Settings** button. Pick the folder the Open video window starts in, and the folder exports are saved to.
- Fixed: exports and the 📁 button now always use the export folder you picked (default stays Videos\YT Ready).

## 1.0.1

- Fixed: the close (X) button and Esc in the **?** window did nothing.

## 1.0
First public release.

- Cut, music (files and YouTube links), blur boxes, speed controls and several YouTube formats.
- GPU export with AV1, HEVC and H.264, and automatic fallbacks.
- AV1, HEVC and H.264 input, including iPhone HDR.
- Installer with a progress window.
- In-app updates: **?** > **Check for updates**.
