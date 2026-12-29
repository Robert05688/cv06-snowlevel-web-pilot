# CV06 SnowLevel - web pilot

Static Unity web build for desktop keyboard and mouse testing. Open the published Pages URL, select Start game and click the game canvas. E advances dialogue; WASD/arrows move; Space jumps; Left Shift rolls; hold left mouse and drag to look; R restarts after Victory or Game Over; Escape exits full screen. Five plus symbols represent lives; the green bar represents health.

The original Spanish in-game text is retained. Only the compiled web build and this launch page are distributed. Editable Unity source and private feedback are excluded.

Build: Unity 6000.7.1f1, only Assets/SnowLevel/SnowLevel.unity enabled, Gzip with JavaScript decompression fallback, WebAssembly threads disabled. The web copy is separate from the original submission. Deployment and browser validation results are recorded locally by the teacher.

Web-only compatibility: automatic pointer lock is disabled and camera look uses left-button drag. Lives use a portable ASCII plus glyph because the original heart glyph did not render in the tested browser. These changes apply only to the separate web copy; scoring, health, physics and outcome rules are retained.
