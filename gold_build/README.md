# Gold build

[Play ButtonPath](https://yuanqu-peter.github.io/buttonpath_build/gold_build/). Choose any of the ten levels directly from the title-screen grid.

Released December 1, 2026, using Unity 6000.3.22f1 and the ButtonPathTouch template from [Team200 commit `667f9f2`](https://github.com/Firemanwolf/Team200/commit/667f9f248e1ff339a61deb1563ed12ca20b982f4).

The Level 4 tutorial now lets you place Jump or Speed Up on the starting button and try a run while the platform slot is still empty. The highlighted slot stays available when you are ready to place the platform.

You can now drag placed commands between buttons and preview commands on hover. A dashed trail shows the character’s last attempt. After three failed runs, you can choose a hint from a two-star solution. The completion panel shows the three-star time target, and Level 10 has a simpler layout and inventory.

All 32 simulation checks passed during the WebGL build. In desktop Chrome, the ten-level menu and Level 1 tutorial loaded. In Level 4, Jump and Speed Up combined into Long Jump on the starting button. The character ran with the platform slot empty. Placing the platform after retrying advanced the tutorial to step two.

The [build manifest](build-manifest.json) records the size and SHA-256 checksum of each game file.
