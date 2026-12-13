# Changelog

## 1.2.1

- New: slide a song past the start or end of the video and that part is simply cut off, in the preview and in the export.
- Fixed: a song or layer that runs past the end of the video now gets its free room on the timeline.

## 1.2

- Fixed: a video layer placed after the main video now exports its frames (real black clip joined on, frame rate pinned).
- New: **🖼 Add image**. Put a picture, logo, sticker or GIF on top of the video (or drop image files on the window).
- Each picture gets a block on an **Image track**. Drag its ends to choose when it shows, drag it up or down to move it to another track (higher tracks are on top). More Image tracks appear as you add pictures.
- New: **🔤 Add text**. Type text, pick its colour, optionally a dark box behind it. It lives on the Image tracks like a picture.
- New: **✂ Cut out** button under the video (next to Play). Select a part on the Video track, click it, and that part is removed, also from the middle of the video.
- Image tracks only show while they're in use. Right-click an Image track to remove it.
- New: **several videos at once**. Pick several in 📂 Open video (Ctrl or Shift click) or drop them on the window: the first is the main video and every other one goes straight onto its own Layer track, one after another. Nothing is joined or re-encoded.
- New: **➕ Add video** (or drop video files on the window while a video is open). Each added video goes on its own new Layer track after the current end. Slide its bar anywhere, drag it on the preview to place and resize it (or "Fill the frame"), trim its ends and set its volume. Its sound is mixed in. The main video is never replaced.
- The timeline keeps free room after the last layer, so layers can be dragged **past the end of the main video** easily: the project gets longer, shows black with the layers after the main video, and the export includes it.
- Each Layer track has a red **✕** at the left end of its row that removes the track with its items (Ctrl+Z undoes it). Also in the right-click menu.
- AV1 layer clips get a small preview copy (like the main video does), so they play in the preview and the preview carries on from the main video into the layers. The export still uses the originals.
- Image tracks are now called **Layers**. Sliding a layer sideways never changes its track, and dragging never creates a track: use right-click > **Move to a new track**. The time scale no longer shifts under the mouse while you drag.
- Layers **snap** (and stay snapped) to each other's edges, the main video's end, the start and the playhead (white dashed line), so clips line up seamlessly. Hold Alt to move without snapping.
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
