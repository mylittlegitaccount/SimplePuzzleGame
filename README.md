# Simple Puzzle Game

Jigsaw puzzle game for the iPad mini 2 (iOS 12.5), as a web app. One file, no build step, no dependencies.

## Put it on the iPad
1. On github.com create a new **public** repository (for example `pussel`).
2. Upload `index.html`, `apple-touch-icon.png` (the home screen icon) and this README (Add file, Upload files, Commit). To update later, upload the changed file again with the same name.
3. Settings, Pages, Source: **Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. After a minute the game is at `https://YOURNAME.github.io/pussel/`. Open it in **Safari** on the iPad.
5. Share button, **Add to Home Screen**. After an update, close the app fully and reopen it (or reload in Safari) to get the new version.

## Updates on the home screen
At start (and whenever the app is reopened) the game fetches the page from GitHub and compares its build id (`<meta name="build">` in the head) with the one that is running. If they differ, the new version is loaded automatically. It never reloads during a puzzle or while you are typing a key. Upload the new `index.html`, wait a minute for GitHub Pages, then open the app. A home screen app that was added before this exact check existed must be removed and added again once.

## Pictures
- **Without a key:** pictures come from Wikipedia article lead images (animals, flowers, landscapes, paintings, cultural buildings). Nothing to set up.
- **With a free Pixabay API key:** pictures come from Pixabay instead, with people-tagged pictures skipped. The key is checked every time the game starts. If it works, the key field is hidden. If it is missing or does not work, settings open at start with the field visible, and the game uses Wikipedia pictures.
- Themes: animals 25%, flowers and plants 25%, landscapes 25%, art 15%, cultural buildings 10%. The fourth picture on the selection screen is blurred, as a surprise.

## Settings
- **Bitstorlek:** the size of the board, from 50% to 100% in steps of 2%. 100% means the board fills all the room next to the list (this is also the size that decides how many pieces a new puzzle has, roughly 240 on an iPad mini 2). Smaller values shrink the board: a black border grows around it and the list gets wider to use the room. The number of pieces never changes with this setting, so a puzzle in progress can be continued with a new size; the change applies when you leave settings.
- **Svårighet:** piece count is separate.
  - Lätt: every piece has its own clearly different shape, edge pieces come first in the list, pieces snap from far away, outlines are clear.
  - Medel: slightly varied shapes, normal snapping.
  - Svår: all knobs look identical, faint outlines, pieces must be placed quite precisely.
- Settings never delete an unfinished puzzle. Changing the difficulty updates the snap distance and the outlines of a running puzzle at once; the piece shapes change with the next new puzzle. Changing the size (board size) also applies at once.
- **Test (visa beröringspunkter):** a checkbox, see "Test checkbox" below.

## Playing
Drag a piece sideways out of the list on the right. The board fills the screen next to the list and is fixed (no panning or zooming); thin black lines mark its top and bottom. The two arrows above the list make the pieces in the list bigger (left) or smaller (right), 2% per tap, and the list gets wider or slimmer to fit them. The board adjusts to the room that is left. A piece placed in the right spot snaps and locks. Matching pieces join. The back arrow under the list saves the puzzle (Fortsätt). The settings button (cog) sits to the right of the back arrow; the timer pauses while settings are open. The list has no scroll bar; swipe it (it has momentum, and it scrolls even while another finger touches the board).

## Test checkbox (touch debugging)
In the settings there is a **Test** checkbox (it is remembered). If it is ticked when you are on the puzzle screen, a transparent canvas covers the puzzle and draws every touch point the screen reports (magenta dots, blue lines between points of one finger). A readout at the top shows the latest x/y, the number of points, how many different x and y values were seen (a coarse grid gives low numbers) and points per second. **Rensa** clears the drawing. Touches still reach the puzzle underneath.

## Touch handling
The game no longer cancels every touch: only the start of a touch on the board or list is cancelled (needed so iOS does not take over the drag; buttons are left alone), while the touch-move listener is passive. Half-finished drags are cleared whenever you leave or return to the app, start a puzzle, or put down a single new finger. The Test readout ends with `ptr`, `tg` and `md`, which show what the game believes is being held (`-` and 0 when nothing is), then how many touches reached the board and the list, how many touches iOS cancelled and how many move events the game received, and the last reason a touch was or was not accepted (`ok`, `busy`, `nopiece`, `home`, `drag`, or the error message if a drag could not start)., pieces are moved with plain 2D transforms instead of `translate3d` (which gave every piece canvas its own GPU layer), and pinch-zoom is blocked with a gesture handler. The page is fixed in place, so it cannot pan.

## Memory use
Pieces are only live canvases while you drag them. Everything else is a plain image, which uses far fewer GPU layers and less memory on the iPad mini 2. The Test overlay canvas is drawn at 1x resolution for the same reason.

The readout has a second line ("after:") written after the game has handled each touch move: what is held (`ptr`, `tg` with its mode and whether a piece was under the finger), how many list moves were handled, and why the list drag was last cleared.

## Touch ids
iOS 12 can hand out negative touch identifiers (the readout showed one like -803882974). The game used to treat a negative id as a mouse, which silently stopped every drag and list scroll once iOS started using negative ids. The mouse now has its own marker (`"m"`), so any touch id works.

## Rotation
After the iPad is rotated the board is fitted again several times over the next second, because iOS reports the new screen size late.

## Version
The version is shown at the bottom of the settings. It lives in `<meta name="build">` in the head of `index.html` and is also what the home screen auto-update compares. Whoever changes the file (a person or an AI) must increase it by 0.01 each time.

## Customise
Top of the script in `index.html`: `TOLK` (snap distance per difficulty), `jit()` (shape variation), and the `TH` list (themes, weights, search words, Wikipedia article names).
