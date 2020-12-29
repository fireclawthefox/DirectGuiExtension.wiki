Using the grid sizer, you can place multiple elements in a grid layout. Means all elements are placed at a specific position within the grid and the rows and columns will scale up to the largest element that they contain.

## Options

**items**: List of DirectItemContainer<br>
This list contains all items that are added to the container. If you plan to add items by this parameter, you should also reparent them to the box sizer. The list will also be updated and elements reparented if they are passed by the addItem command.

**itemMargin**: Tuple of 4 or LVecBase4f<br>
The margine controls the space between the items inside the grid sizer.

**numRows**: integer<br>
The number of rows that are created for the grid

**numColumns**: integer<br>
The number of columns that are created for the grid

**autoUpdateFrameSize**: Boolean<br>
If set to True, the frame size of the grid sizer will be updated to the maximum extend of all the items it contains. If set to False, the sizer will keep the frameSize it was initially set to.

_Note_: If you plan to pack this element into a DirectAutoSizer, you should set this to False.

**boxAlign**: any of TextNode.ALeft, ARight, ACenter<br>
Used to set the align of elements within a cell

## Functions

**addItem(widget)**:<br>
Add another widget to the box sizer

**removeItem(widget)**:<br>
Removes the given widget from the box sizer. Returns 1 if the item was successfully removed, 0 otherwise.