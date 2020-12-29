Simple date picker showing a month in a clickable grid layout.

## Options

**year**: integer<br>
The to be displayed year

**month**: integer<br>
The to be displayed Month

**day**: integer<br>
The to be selected day

**normalDayFrameColor**: Four-state color value<br>
Color values for a normal, not-selected, not-current day

**activeDayFrameColor**: Four-state color value<br>
Color values for the selected day

**todayFrameColor**: Four-state color value<br>
Color values for the current (as of set in the system) day

## Functions

**getDay**<br>
**getMonth**<br>
**getYear**<br>
Return the respective selected day, month or year as integer from the calendar

**setDay(int day)**<br>
**setMonth(int month)**<br>
**setYear(int year)**<br>
Sets the currently selected day, month or year respectively

**getDate**<br>
Returns the selcted date as a datetime object

**get**<br>
returns the same as `getDate`