# Shadow Studio

A browser-based light and shadow puzzle game. Move the lamp and rotate the cutout to align its projected shadow with the dotted target.

## Play locally

Open `index.html` in a modern browser. No installation or build step is required.

## Controls

- Drag or tap the canvas to move the lamp.
- Use Rotate left and Rotate right for larger turns.
- Use the 2.5° buttons for fine rotation.
- Use the arrow buttons or keyboard arrow keys for precise lamp movement.
- Hold Shift with an arrow key to move farther.
- Press [ or ] to rotate.
- Enable sound using the sound button.
- Select Next shadow after aligning the target.

Levels are generated deterministically. Later levels use more complex silhouettes, finer target rotations and tighter alignment tolerances. Progress is saved in browser storage when available. Matches never snap automatically.

## Project files

- `index.html` contains the game, styles and JavaScript.
- `README.md` contains this guide.

## Hosting

Upload `index.html` to a static hosting provider. No dependencies or build commands are needed.

For Netlify, deploy the folder containing `index.html`. For GitHub Pages, enable Pages for the repository and select the branch containing `index.html` as the source.

## Technology

HTML, CSS, Canvas 2D, JavaScript and the Web Audio API.
