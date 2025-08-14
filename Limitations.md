> [!WARNING]
> This page is a work in progress.

## Current Issues

| Summary | Status | Last Updated |
| :------ | :----- | :----------- |
| Box can be positioned outside of the window. | Confirmed | 04-08-2025 |
| Box can be covered or cover a wall. | Confirmed | 04-08-2025 |
| Control bounds hitbox is imprecise | Investigating | 04-08-2025 |
| Box can be covered by the panel. | Confirmed | 04-08-2025 |
| Scaling size may be too large or small. | Confirmed | 04-08-2025 |
| Drag-click may persist if mouse leaves the window. | Confirmed | 04-08-2025 |

### Box can be positioned outside of the window

<!--

This is a previous issue that has been re-opened as a solution has been implemented in 1004.x, but by design this may persist for a future feature.

**Current Thought**: An implementation with a CMake switch that could toggle the bounds off, as a feature may include a movable

-->

### Box can be covered or cover a wall

### Control bounds hitbox is imprecise

### Box can be covered by the panel

### Scaling size may be too large or small

### Drag-click may persist if mouse leaves the window



## Archived Issues



| Summary | Status | Last Updated |
| :------ | :----- | :----------- |
| Memory safety. | Continually Improving | 04-08-2025 |
| Walls cannot be removed. | Resolved | 04-08-2025 |
| Walls can be marked more than once. | Resolved | |
| Gdi32 graphics may flicker. | Resolved | 04-08-2025 |
| Generating may take time. | Resolved | 04-08-2025 |

### Memory safety

Memory safety was an issue in earlier versions of the program as there were functions will no null checks or guards. With each version, more checks and guards have been implemented. It is not recommended to use a previous version.

### Walls cannot be removed

**v1005.0**: This version contains the implementation of the wall removal, with no issues.
**v1002.0**: This was a version that during development experimented with the removal of walls but the implementation was unsuccessful.

### Walls can marked more than once

### Gdi32 graphics may flicker

Multiple attempts have been made to ensure the window painting does not cause flickering throughout the versions.

**v1005.0**: This version re-implemented the message loop with the non-blocking `PeekMessage` function instead of the `GetMessage` function. This was implemented similar to a game loop, with a `Sleep` function call to prevent high CPU usage. This has been successful in combination of the previous version (v1004.x)'s techniques.

**v1004.x**: This set of versions included an implementation of double buffering the user interface by creating a second device context and bitmap to draw off screen, then copying this to the window surface. Additionally, only required regions of the window was invalidated instead of the whole client area.

**v100{1, 2, 3}.x**: This had a timer, ticking to call the paint operation. Also, painting after each message was processed by inserting the custom paint function `Window_OnRun` in the message loop. By the second version, the timer was removed as it cause high CPU.


### Generating walls may take time

**v1004.2**: This version introduced the "Generate" button, randomly creating a set of walls based on the window size. This would take time.
