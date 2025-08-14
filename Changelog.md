## Version History

### Version 1005.0 (04-08-2025 - 191d606)

This version is complete rewrite based on the Context structure, avoiding static or global variables. More functions have been updated to prevent side-effects. The user interface has been re-designed for a more modern appearance.

* UI Interaction
  * Added canvas drag-click for rapid wall creation/removal.
  * Added `I` shortcut for panel visibility.
  * Added `G` shortcut for grid line visibility.
  * Added hover indication over controls.
* UI
  * Updated font to "Segoe UI".
  * Redesigned UI for modern look.
  * Panel no longer spans full width.
  * Message loop uses `PeekMessage` for faster updates.
  * Updated text rendering via `DrawText`.
* Graphics
  * Expanded colour palette.
* Architecture
  * Modular architecture based on `Context`.
  * Switched to `wWinMain` for full unicode.
  * Build system migrated to CMake + Microsoft Cl.
* Types and API
  * Renamed `Vector` -> `DynList`.
  * Renamed `Position`/`Size` -> `Vector2`.
  * Conversion utilities: WinTypes <-> BlokTypes, Direction -> Vector2.
  * Added `DynList` node removal.
* Modules
  * Extracted State module (UI abstraction).
  * Extracted Graphics module (GDI tools).
  * Extracted Arguments module (not dependant on rest of the application, except WIN32 SHELL32).
  * Added encapsulated Viewport UI module.
* UI Logic
  * Re-implemented event functions.
  * Abstracted UI, uses state interaction methods.
  * Modular controls with separate update functions.
* Cleanup
  * Removed file-scoped static variables.
  * Flattened model folder structure.
  * Removed unused functions/structures.
* Documentation and Naming
  * Updated technical documentation.
  * Pointer -> `p`, Handle -> `h`.
  * Static functions -> `_st<file><function>()`.
  * Function names -> `st<file><function>()`.
  * Structures/Enumerations -> `_` + Pascal Case.
  * Typedefs -> `T` + Pascal Case.
* CLI Arguments
  * Added optional separate x and y scaling flags.
  * Fixed negative scaling values.
  * Non-case sensitive CLI parsing via `_wcsnicmp`.
  * Added `TParsedArgs` for parsing result; removed `TArgs`, merged with `TContext`.
* System
  * Added mutex for single instance - disabled by default.
  * New codename (st for sandstone).
  
<!--
Box may appear outside of bounds.
Box may be covered by panel (may persist by design).
Scaling values may disort grid.
Drag-click may persist if mouse leaves window.
Imprecise hitboxes on Controls - it is a GDI thing? It's fine on Linux.
--> 

### Version 1004.2 (26-10-2024 - 9e02bfc)

* Updated console logging system.
* Re-implemented result system.
* Re-implemented "Clear All" button.
* Implemented visual vector capacity progress bar control.
* Improved doxy documentation.
* Implemented double buffering.
* Implemented scale CLI flag.
* New codename "Neon" (shortly removed).
* Updated box style.
* Updated colour scheme.
* Updated to use the "STRICT" macro.
* Updated internal architecture.
* Updated conventions:
  * Pascal case for types and functions, all prefixed with Blok.

<!--
Gdi32 graphics flickering.
Specified scaling can be too big or small.
Box can go under the panel.
Generating random obstructs can take time.
-->

### Version 1004.1 (05-02-2024 - 1e3ee85)

* Implemented the "Clear All" button.

<!--
Regions cannot be unmarkd
Gdi32 flickers
Clear All bounds area is small.
-->

### Version 1004.0 (26-01-2024 - 0cdd2ce)

* Improved memory safety.
* Updated colour scheme.
* Updated default theme to dark mode.
* Implemented boundary system.
* Implemented collusion system.
* Converted result macros to the TResult enum.
* Updated conventions:
  * Types are prefixed with T.
* Removed doxy documentation.
* Renamed:
  * WindowWrapper -> TWindow.
  * Window -> TNativeWindow.
  * Mark -> TPosition and TDimension (Generalised).
* Removed redundant window functions.
* Merged window event functions with action functions.
* Merged window files.
* Updated all window functions, except new and free, to static.
* Added new arguments module.

<!--
Regions cannot be unmarked.
Gdi32 flickering.
-->

### Version 1003.0 (22-07-2023 - 858f1fe)

This version continued the focus on internal architectural changes, but worked on the user interface.

* Implemented light and dark mode, specified by command line arguments.
* Inverted colours
  * Walls are now coloured.
* Updated typedefs to simple structs.
* Improved doxy documentation.
* Renamed objects:
  * Block -> Square.
  * Grid -> Vector.
* Improved memory safety.
  * Implemented WindowWrapper check type.
* Implemented vector resize.
* Added new CompassRose type.
* Added new store module.
* Added new theme manager.
* Re-implemented debug console using AllocConsole.
* Added integer-based macro error codes.
* Added new argument parser.
* Updated program (application) data to be static.
* Updated to use the wide character versions of functions.
* Updated conventions:
  * Pascal case for types.
  * Camel case for functions, with blok as a prefix.
  * Screaming snake case for macros.
  
<!--
Issues in this release:
- Regions cannot be unmarked.
- Vector can store duplicate mark regions.
- The square can be moved out of the window region.
- The square can be covering a mark region without indication.
- Gdi32 graphics can flicker.
-->


### Version 1002.0 (16-02-2023 - 6e343cf)

This version focused on improving the code quality, readability, documentation and espcially memory safety as a lot of function would not validate pointers before use.

* Improved Memory Safety.
  * Added NULL if guards to functions.
* Flattened source folder structure.
* Extracted window events to separate action functions.
* Invert if statements for guard clauses.
* Added doxy documentation.
* Removed timer control.

### Version 1001.0 (13-10-2022 - 757eebc)

This version was the first to be tracked via Git and could be seen as a minimial viable product, but was not as memory safe or polished as some of the newer versions. Some features may seem broken. At the time, there was no clear path on what *blok* would become.

The first few commits involved:
* Improving the README file.
* Figuring out what to put in the README file.

### Version 0 (17-09-2021)

This version was not tracked within the Git History; however, a recreation of this version can be seen in the *System and History* wiki page. This was the most experimental version as this was to understand the concepts of window creation and painting to the surface or device context.

