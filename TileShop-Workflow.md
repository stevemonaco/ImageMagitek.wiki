# For New Projects

This preliminary workflow is tested for SNES. 

1. File -> New Project.
2. Project -> Add Data File. **Warning**: You should keep all data files in the same directory as the project file or within a child directory of the project file until better tested.
3. File -> Save Project.
3. Double click the newly added file. Locate the graphics.
4. Project -> Add Scattered Arranger Definition.
5. Select graphics from file (green overlay). Drag and drop onto the Scattered Arranger (purple paste overlay). Click SaveAsElements button to apply the paste.
6. File -> Save Project.
7. Project -> Add Palette Definition.
8. Drag the Palette from the Project Tree and drop onto the Scattered Arranger.
9. Drop-down the available Palettes in the Scattered Arranger to select the added palette. Click ApplyPal and click the elements in the arranger to apply the palette.
10. File -> Save Project.

From here, you can edit selected Scattered Arranger elements in real colors in the Pixel Editor or edit the palette (double click in the Project Tree).

There is no undo at the moment, so clicking save and applying pastes as SaveAsPixels will immediately modify the underlying files. Closing, discarding changes, and reopening is necessary for now.