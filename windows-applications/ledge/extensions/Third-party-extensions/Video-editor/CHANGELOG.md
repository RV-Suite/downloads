# Video editor changelog

## 1.6.0 (2027-01-01)
- New name: Video Editor. Search also finds it by its old name and everyday words. Fuller description on its About tab.

## 1.5.1
- FFmpeg's address follows the new folder on the public download page (extensions/Third-party-extensions/Video-editor). The old address still works.

## 1.5.0

- FFmpeg now downloads from Ledge's own GitHub (RV-Suite/downloads › tools/ffmpeg) first, with its licence and source, and from BtbN when that copy isn't there. Same checksum check.
- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer.

## 1.4.0

- **Circle menu** (needs Ledge 3.2.0): Right-click a clip on the timeline: split, delete, speed, volume and more in a circle. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- The words on the timeline use the same letters as the rest of Ledge on Windows.

## 1.3.1
- Dark mode: the times on the timeline and the "Drop a video here" hints are readable, and the chosen scene, frame and colour are outlined in Ledge's accent, which stands out on dark.

## 1.3.0
- **Scenes**: a video can have several scenes that play one after another, like chapters (a title card, a demo, an end card). The scene list is on the left, and a Scenes row on the timeline shows where each one starts and ends. Click a scene to go to it and see its settings. Drag scenes to reorder them. Right-click a scene to Duplicate, Rename, Move it, Save it as a template or Delete it. The layers that belong to a scene (text, blur, camera…) move, copy and go away with it. A transition can join two scenes. A project with one scene works exactly as before.
- **New scene**: starts as an empty title card (with "Your title" to type over), a copy of the last scene, or one of your templates (▾ next to New scene).
- **Camera bubble** (Camera button): your face video as a picture-in-picture bubble. Use a video file, one already in the project, or **Record from my camera now** (pick the camera and microphone, see yourself, record, stop; Windows uses the webcam through FFmpeg). Round, rounded or box shape; the four corners or anywhere (drag it); size; border and border colour; mirror like a selfie; tilt; opacity; where in the camera video it starts; and the camera video's own sound (your voice) is mixed in on export.
- **Camera move**: a Zoom layer can now glide slowly from one view to another (green box → red box), easing in and out, like a film camera. "Go to the start / end", "Start / End on the whole picture", "Swap" and "Over the whole scene". A camera bubble is never zoomed by a camera move.
- Settings › Scenes and camera (new): what a new scene starts as (Empty, Copy of last, A template), how long an empty scene lasts, the camera bubble's shape, place, size, border colour and mirror, and the camera and microphone to record from.
- The toolbar is a little more compact (Undo and Redo are icons; "Picture / logo" is now "Picture"), so it stays on one line with the new Camera button.
- Fixed: when the timeline was scrolled, bars could be drawn over the track names on the left.

## 1.2.0
- **Any background colour**: a new colour picker everywhere a colour is chosen (canvas, part background, text): quick colours, your saved colours (+), recent colours, and "More colours…" with a colour square, a hue bar, a hex box and "From video" (click any pixel in the preview).
- **The canvas edge always shows**: the area around the canvas in the preview is a checker "work table" (or grey, dark, light) with a white edge line and the size written above it. It is never in the export. Optional safe-area guides.
- **Drag the canvas to any size**: grab the white squares on the canvas edge. The anchor (the orange dot, chosen in a 3×3 grid) stays still. Shift keeps the shape, and it clicks to 16:9, 9:16, 1:1… (Alt: no clicking). Free-placed parts and layers stay where they are.
- **Turn, tilt, move and resize a video in the frame**: click the video to get a blue box with 8 handles and a round turn handle. Drag inside to move, corners to resize, the round handle to turn (it clicks to 0/90/180°, Shift turns in 1° steps). New **Free** mode alongside Fit/Fill/Stretch, plus X/Y/W/H boxes, a turn/tilt slider with −1°/+1°/0°, flip left-right, flip upside down and opacity. Arrow keys nudge it, double-click puts it back.
- **Masks** (show only part of a video): rectangle, rounded, circle, draw your own shape (click points in the preview) or from a picture (black hides, white shows). Soft edge and "show outside, hide inside". The mask moves, turns and flips with the video.
- **Transitions**: click the diamond between two parts on the timeline. Cut, Fade, Dip to black, Dip to white, Wipe, Slide, Circle open, Zoom in, Dissolve, Diagonal; length 0.3–5 s (drag the diamond or type it); direction for Wipe and Slide; "Use for all joints"; "Play it". The two parts overlap during a transition, so the video gets shorter by that much, and the sound crossfades too.
- Project: "Fade in at the start, out at the end".
- Settings › Editor (new): around the canvas, show the canvas edge, safe-area guides, clicking to shapes while dragging, the resize anchor, your saved colours, how turning clicks, the Shift step, what new joints get (Cut, Fade, Dip to black) and their length, the mask soft edge. New projects can fade in and out.
- Fixed: splitting a part lost its Fit/Fill position and zoom (1.1.0).
- Projects made with 1.0.0 and 1.1.0 open and export exactly as before.

## 1.1.0
- Canvas: choose the shape of the finished video at any time (Canvas button, or click empty space in the preview): like the first video, 16:9, 9:16, 1:1, 4:5, 4:3 or a custom size; size 720p / 1080p / 4K. Text, blur and logos keep their place in the frame.
- Background where a video doesn't fill the canvas: black, a colour, or a blurred copy of the video.
- Each video part (and picture on the video track) gets "In the frame": Fit, Fill or Stretch, with position (drag in the preview, or Left / Centre / Right, Top / Middle / Bottom), zoom up to 400%, its own background, "Use for all parts" and Reset.
- Adding a video of another shape shows a small note: make the canvas that shape, keep it, or don't ask again.
- Settings › New projects: canvas shape and size, how videos go in, background, ask to switch, pictures like videos.
- Phone videos stored sideways (with a rotation note) now come in upright with the right size.
- Preview, Capture frames and Export use the same placement, so they match.
- Export size (1080p, 720p, 480p) now limits the short side, so a vertical video exports as 1080 × 1920 instead of being squeezed to 1080 high.
- Projects made with 1.0.0 open and export exactly as before.

## 1.0.0
- First release (separate extension, not in the installers).
- Editor window:
  - media list, preview with playback, timeline with layer tracks, video, sound and one music/voice track
  - undo/redo
  - autosave and reopenable projects
- Editing:
  - cut, split, delete, reorder and trim parts; join videos
  - simple fade between parts
  - crop with shapes
- Layers: text, blur (blur, pixelate, black box; round option), picture/logo, zoom. Each can stay still or follow keyframes, with fade in/out.
- Capture frames: one frame, or many over a range (every N frames, every N seconds, exact number, skip same-looking). PNG/JPG/WebP to ZIP, folder, Copy deck or Image editor.
- Export: MP4, WebM, GIF, MP3, M4A and Frames ZIP; size, quality, speed; fast "Same as original" for plain cuts; replace original (Recycle Bin).
- Connects: offers "video.edit" and "video.add-layer"; Send to / drag out; Screen recording 1.2.0's Edit opens here (can be turned off).
- FFmpeg downloaded once on first use (checksum checked), or use your own.
