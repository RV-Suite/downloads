# Image tools changelog

## 1.6.0 (2027-01-01)
- New name: Image Studio. Search also finds it by its old name and everyday words. Fuller description on its About tab.

## 1.5.5 (2027-01-01)
- One spelling everywhere: colour.
- Corners follow Ledge's corner style. Needs Ledge 3.9.0.

## 1.5.4

- **Run on**, at the top of the Enhance tab and in Settings: Automatic, Processor only, or one of your graphics cards by name.
- Automatic now works on every PC: if the graphics card can't do a picture, the processor finishes it with the General model and the result says so. Ledge remembers it, so the next picture doesn't wait for the card first.
- Processor only shows just what runs without a graphics card (General and Art).
- The line above the button says about how long the picture will take.

## 1.5.3

- Fixed: models that use the graphics card could stop at the first part, because Windows resets a graphics card that is busy for too long. The work now goes to the card in smaller packs. If the card still stops, Enhance tries once more by itself in the smallest steps.
- When something goes wrong, the message stays until you close it. It says what happened and what to do, with **Use General instead** (needs no graphics card), **Try again** and **Copy the details**.
- Enhance no longer waits forever when the graphics card is gone.

## 1.5.2

- While a picture is enhanced, a ring on it shows the percentage and the time left, with Stop. Small pictures are done in one go, so there the percentage is an estimate from how long earlier pictures took.
- **Drag out** on the before and after view: drag the enhanced picture into any app, onto another Ledge tool, or onto a canvas.
- With canvas tabs (Ledge 3.5.0), the tab shows the percentage too, and you can work on another canvas meanwhile.

## 1.5.1
- The AI engine's address follows the new folder on the public download page (extensions/Ledge-extensions/Image-tools). The original RePixel release stays the backup.

## 1.5.0
- Ledge 3.3.0 and newer can download the AI engine as a supporting file from Ledge's own download folder (Image-tools/files/engine), with the original RePixel release as a backup.
- **Enhance**, a new tab in the image editor: makes pictures bigger (up to 16×, or an exact width or height) and clearer with AI, on this PC. Nothing is uploaded.
- Six models for photos, small web pictures, drawings, text and new fine detail, plus JPEG block repair, noise, sharpening, face restoring, dust and scratch removal, and coloring black and white photos.
- Ten ready presets, and your own.
- Before and after: a line to drag, side by side, or one at a time, with zoom.
- The result can be saved next to the original, edited further, copied, sent to another tool or dragged out. The original is never changed.
- Enhance tab in the Image tools panel for many pictures at once.
- A guide for each download (the AI engine and every model): what it does, size, maker, license, link, one button, or files you downloaded in a browser.
- "Enhance with AI" in every Send to menu, and in the circle menu.
- Settings › Extensions › Image tools: switch Enhance off, models, models folder, graphics card, PNG or JPEG, photo information, place and date.
- Works with Ledge 3.2.0 and newer. Ledge 3.3.0 can offer later versions by itself.

## 1.4.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: add pictures, edit the picture you copied, edit a file. Right-click the picture in the image editor: the drawing tools, shapes, crop, undo and what you can do with the selected layer. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- Resize has Ready size: 19 sizes for Instagram, YouTube, LinkedIn, X, WhatsApp, wallpapers, prints and passport photos. Fill and cut, fit inside, or fit with bars in your color.
- Your own ready sizes: Settings › Extensions › Image tools.
- New Watermark tab: words (any language) or a logo on every picture in the list, in nine places or all over, with size, strength and a live preview.

## 1.3.0

- New in every Send to menu: "Add to Image tools". One or many pictures from any tool (Drop Ring, Copy Deck, Video editor frames…) go to the picture list, ready for one job on all of them.
- Works with Drop Ring: right-click a picture or result › Open in Drop Ring.

## 1.2.1

- The long notes (where results go, compressing, converting, PDF) are behind information icons.
- Needs Ledge 3.1.0.

## 1.2.0

- File size next to every size in pixels: editor status line ("Original 4032 × 3024 px · 3.8 MB JPG → Output … · about 640 KB"), the picture list, results and the "Add from clipboard" list.
- Each picture in the list shows "→ about … with these settings" before you run.
- Drag and drop everywhere: drag pictures and results out of the list, the Preview window and the editor (new Drag out button in the top bar; the tag on the picture is now blue). Drop pictures onto the panel, or onto the editor's canvas to add them as layers.
- No doubled controls: Compress has one choice "Make it smaller by: Quality / Target file size" and one quality row (the custom number shows only for Custom); "Longest side" lives only in Resize; Resize shows only the fields of the chosen way; Convert shows Quality only for JPEG/WEBP; Paste and its recent list are one button; Remove all shows only when there are pictures.
- Editor: one Undo/Redo also steps back brush and selection strokes; Merge down has its own icon; tabs fit in two rows.
- Settings › Image tools › Size and drag: show file sizes, work out the output size, size units, drag on the picture, format of dragged pictures.
- Needs Ledge 3.0.0_preview10.

## 1.1.0

- Drag out: a "Drag out" handle on the picture (or Alt+drag on the canvas) drags the edited picture into any app or
  onto a Ledge tool. Pictures go out as PNG (JPG in Settings › Connections).
- Send to button: Copy Deck, clipboard history, Read text in picture, Tasks…
- Receives "Open in Image editor" from every Send to menu and drops on its bar icon. Needs Ledge 3.0.0_preview9 (SDK 1.2).

## 1.0.0
- First release as a separate extension (moved out of Ledge.exe in Ledge 2.9.0; same features as Ledge 2.8.1).
