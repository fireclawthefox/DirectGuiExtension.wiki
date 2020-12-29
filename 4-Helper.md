The helper class contains some functions to get more accurate positions and sizes of DirectGui widgets

## Functions

**getBorderSize(guiItem)**<br>
Returns the border width of the given item if it has an actual frameSize and correct frameStyle. Otherwise returns (0,0)

**getBounds(guiItem)**<br>
Returns either the bounds of an element or if those are none but a frameSize is given, it will return the frameSize

**getRealWidth(guiItem)**<br>
Returns the width of this item including border size and scale factor

**getRealHeight(guiItem)**<br>
Returns the height of this item including border size and scale factor

**getRealLeft(guiItem)**<br>
Returns the left bounding value including border size and scale factor

**getRealRight(guiItem)**<br>
Returns the right bounding value including border size and scale factor

**getRealTop(guiItem)**<br>
Returns the top bounding value including border size and scale factor

**getRealBottom(guiItem)**<br>
Returns the bottom bounding value including border size and scale factor