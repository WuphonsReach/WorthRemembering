# Pull request draft: copyable name on the Details tab

This branch holds only the screenshots and this draft. The code change is on the
[`copyable-name`](https://github.com/WuphonsReach/WorthRemembering/compare/main...copyable-name)
branch. Everything below the line is the proposed pull request text.

---

## Details: make the player name copyable

On the Details tab, click the player's name, then press Ctrl+C to copy it. This works
the same as the email and Discord lines on the About tab. I use it to send mail to a
player I have a note on: paste the name into the mail's "To" box.

The surname in the screenshots is blacked out for privacy.

| Before the click | Hover | After the click |
| --- | --- | --- |
| ![The Details tab with the name shown as usual](https://github.com/WuphonsReach/WorthRemembering/raw/copyable-name-assets/details-name-before.png) | ![The tooltip "Click, then Ctrl+C to copy." under the name](https://github.com/WuphonsReach/WorthRemembering/raw/copyable-name-assets/details-name-hover.png) | ![The whole name selected, ready for Ctrl+C](https://github.com/WuphonsReach/WorthRemembering/raw/copyable-name-assets/details-name-selected.png) |

### What changes

- Only `UI/Details.lua` changes (58 lines added).
- An edit box with no border lies over the name. It always holds the name, with
  see-through text, so the name looks the same as before.
- On click, the box shows the name selected and the normal name label hides. Esc,
  Enter or a click elsewhere puts the label back. Typing changes nothing.
- It copies `ns.TargetNameFor(record)`, the name as `/target` takes it. On Forever that
  is "Name Surname", and mail accepts it. A record known only by its GUID has no name,
  so the box doesn't show for it.
- "Select a player" still works as the link to the Players tab. The box shows only for
  a real player.
- Like the About tab's boxes, the box keeps the keyboard until you click elsewhere or
  press Esc. I left this as it is, to match the About tab.

### Why the box always holds the name

My first try left the box empty until the click. Then the click put the cursor at
position 0, the text appeared, and the release counted as a drag. Only the start of
the name stayed selected, up to the mouse pointer. With the text already in the box,
as on the About tab, one click selects the whole name.

### Testing

- I tested the same method on Forever as a small separate addon that hooks
  `ShowPlayerDetails`, `BuildDetailsPanel` and `RefreshDetails`. Copy and paste into
  the mail "To" box works, and one click selects the whole name.
- I then tested this patch itself on Forever (on top of 1.3.1). The name behaves the
  same as the email box on the About tab. It is not tested on retail.
- I did not add a changelog entry, so that you can word it as you like.
