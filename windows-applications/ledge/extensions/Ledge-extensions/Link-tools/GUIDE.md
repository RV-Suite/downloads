# Link tools: how to use it

## Links
1. Copy a link, or type one, in the **Link** page.
2. Open it (also in another browser), shorten it, or save it to **My codes**.

## Make a QR code
1. Choose **Design it** on the Link page, or **New QR code** in My codes.
2. Left: choose what the code holds and fill in the fields.
3. Right: choose a frame, colours, shape and logo.
4. Under the code, Ledge says whether its test scan passed and how wide to print it. **Fix it** repairs the colours.
5. **Save to My codes**, **Download** (PNG, SVG, JPG, WebP) or **Copy**. You can also drag the code into another app.

Scan the finished code with your own phone before you print many copies.

- For print, choose SVG: it stays sharp at any size.
- A see-through code only works on a light, calm surface. "Try it on" shows this.
- More (three dots) › Use this look for new codes keeps your colours, frame and logo for the next code.
- When you close a saved code after changing it, the changes are saved and you can undo that. An unsaved new code comes back next time.
- Everybody who scans a Wi-Fi code can read its password. On your PC, Ledge keeps Wi-Fi passwords and UPI IDs encrypted, so on another PC you type them again.

## Make a page with several links
1. In My codes, choose **New page**.
2. Fill in the blocks, add more, and choose a look. Or use **Blocks + CSS**, or **Paste HTML** (for example a page that Claude made).
3. Choose where the page lives. A QR code only holds an address, so the page must be online somewhere:
   - **Inside the code**: free, no account, works at once. Blocks only, without pictures, best with up to 6 links. A printed code can't be changed later, and anybody who scans it can see what is in it.
   - **My GitHub**: free. Connect your account once (the steps are in the window), then choose **Put it online**. Later changes keep the same address, so printed codes keep working. Not meant for pages that mainly sell things.
   - **Another place**: choose **Download HTML**, upload the file to your website or any host, and type its address in Ledge.
4. Choose **Make the QR code** and design it in the QR studio.

A page on GitHub is public. Ledge asks before a page goes online for the first time. The preview needs Edge or Chrome on your PC.

## Your own frame
Choose **Add your own frame**, or drop an .svg file on the studio.

| Rule | Why |
|---|---|
| Size 1:1, such as 1000 × 1000 | the code is square |
| A square with the id `qr-area`, at least half the width | the space for the code; without it you draw the square in Ledge |
| Only shapes, no photos or animation, at most 1 MB | it stays sharp in print |
| Optional: class `color-1` and `color-2` | you can change these colours in Ledge |
| Optional: a text with the id `label` | you can change the words in Ledge |

Ledge draws the code last, on its own clean square, so a frame can't cover it. More › **Save the frame template** gives a file to start from.

## Circle menu

- Hold the icon: open the copied link, make a QR code of it, a new code, or one of your saved ones.
- Right-click a saved link or code: the same choices in a circle.
- Hold the mouse button and let go on a choice, or let go first and then click. Esc or the middle closes it.
- Turn it off, or hide and reorder the choices, in Settings › Circle menu.
