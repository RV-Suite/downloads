# Copy Deck changelog

## 1.6.0 (2027-01-01)
- New name: Paste Queue. Search also finds it by its old name and everyday words. Fuller description on its About tab.

## 1.5.1

- Corners follow Ledge's corner style (Settings › Appearance › Corners), like every other window.
- Needs Ledge 3.9.0.

## 1.5.0

- **Pasted cards wait at the bottom**: with "Remove cards after a successful paste" on and minutes to wait, each paste becomes one card below the deck with the time that is left. Open it to see its cards. **Keep** puts a card (or all) back into the deck, **Remove now** doesn't wait. New copies stay above it, and Paste Entire Deck doesn't paste the waiting cards again.
- This now also counts for cards you selected and pasted, not only for the whole deck.
- **Several cards move together**: select cards and drag one of them, by its handle or anywhere on the card; all of them move and keep their order.
- **Stop collecting after a successful paste**: a new switch in Settings › Copy Deck (off at first).
- Needs Ledge 3.5.0.

## 1.4.1
- Grid: a narrow side window shows two boxes in each row instead of one big box. The list, the selection bar and the list/grid switch also fit the narrowest side window.
- Says where its updates come from (Ledge's public download page), so Ledge 3.3.0 can check for newer versions and update it (Settings › Updates).
- Works with Ledge 3.2.0 and newer.

## 1.4.0

- **Circle menu** (needs Ledge 3.2.0): Hold the icon: collect, paste all, paste next, copy as text, change deck, new deck. The menus for a deck, its items and the selection open as a circle too. One switch in Settings › Circle menu turns all circles off; then this tool works as before.
- **Paste as**: right-click an item to paste it as plain text, one line, Markdown, JSON, a table (CSV) or a file. With several selected: "Paste them as one".
- **Paste all as one** in the ⋯ menu: the whole deck as one text, a Markdown list, JSON or a file. Pictures and files have no text, so they are left out and you are told how many.
- New: a small card (widget) for the desktop or floating on top of other windows.
- Needs Ledge 3.2.0.

## 1.3.0

- **List or grid**: two small buttons next to Collecting show the cards under each other or as boxes side by side (2 in the pop-up, more in a wide side window). The choice is kept.
- In the grid, dragging, selecting, right-clicking and scrolling to the newest copy work as in the list.
- Needs Ledge 3.1.0.

## 1.2.0

- **Deck Bin**: at the end of the deck list. Decks you clear or delete wait there (5 days unless you change it, 1 to 30 days or until you delete them). Restore a deck or one item, look inside, pause and resume the time, delete for good, or empty the bin.
- **Clear after paste can wait** 0 to 30 minutes. The deck shows "Pasted. Clears in 9 min" with a Keep button. Only the pasted items are cleared. The default deck (★) is never cleared by itself.
- Clear deck and Delete deck ask: Move to Deck Bin, Delete for good or Cancel.
- The newest copy is always in view: the list scrolls to it by itself, also when you open the panel later. It doesn't move while you scroll, select or drag.
- The list scrolls by itself while you drag a card near its top or bottom edge (it did not before).
- The collecting message shows for 5 seconds after switching. The information icon next to it shows On or Off, the message and the shortcuts.
- Needs Ledge 3.1.0.

## 1.1.0

- Select several items: Ctrl+click, Shift+click for a range, Ctrl+A for all, Esc to clear. A bar shows how many are selected.
- Bulk actions: Paste, Move to deck, Delete, and More: paste selected, copy as one text, merge into one item, Send to,
  export (.txt, or .zip with pictures), copy or move to another deck, new deck from selected, move to top or bottom,
  reverse order, pin or unpin, select duplicates, select by kind, remove.
- Undo instead of "Are you sure?": every bulk change shows an Undo button for 12 seconds.
- Fixed: clicking an item low in a long deck jumped the list back to the top. The list now updates only the rows that
  changed, keeps its scroll position for each deck, and has its own scroll area that fits the panel.
- Right-click any item for Copy, Save as, Show in folder and Send to (Image editor, Read text, Tasks, Notes…).
- Drag items out into any app or onto another tool's bar icon. Drag the handle to reorder. Drop things on the deck to add them.
- Receives "Add to Copy Deck" from every Send to menu, and drops on its bar icon. Needs Ledge 3.0.0_preview9 (SDK 1.2).

## 1.0.0
- First release as a separate extension (moved out of Ledge.exe in Ledge 2.9.0; same features as Ledge 2.8.1).
