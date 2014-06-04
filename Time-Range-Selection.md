## Time Range Selection in the Timeline View

You can also select a _time range_ in the [[Timeline View]] instead of a point in time. To select a time range, you must first select a start point with the normal [[Time Selection]] mechanism. After you pick the start time, hold the SHIFT key and then choose the end time. The resulting time range selection looks like the following.

![](http://www.cs.cmu.edu/~azurite/images/time-range01.png)

The start time is indicated as white, dotted vertical line, and the end time is indicated with the orange marker which is used for the time selection.

You can right-click on the selected time range to invoke the context menu.

![](http://www.cs.cmu.edu/~azurite/images/time-range02.png)

Alternatively, the same set of menus can be found in the main menu, and the [[Timeline View]] toolbar.

![](http://www.cs.cmu.edu/~azurite/images/menu-selected-time-range.png)

![](http://www.cs.cmu.edu/~azurite/images/toolbar-selected-time-range.png)



### Select All Rectangles Inside

_Selects_ all the rectangles _inside_ the selected time range. Note that this command first clears all the existing rectangle selections.


### Select All Rectangles Outside

_Selects_ all the rectangles _outside_ the selected time range. Note that this command first clears all the existing rectangle selections.


### Deselect All Rectangles Inside

_Deselects_ all the rectangles _inside_ the selected time range. Note that this command retains all the existing rectangle selections outside the selected range.


### Deselect All Rectangles Outside

_Deselects_ all the rectangles _outside_ the selected time range. Note that this command retains all the existing rectangle selections inside the selected range.


### Show All Files Edited In Range

Brings all the rows whose associated source files were edited during the currently selected time range to the top.


### Open All Files Edited In Range

Opens all the source files which were edited during the currently selected time range in the Eclipse code editor.


***

* Prev: [[Time Selection]]
* Next: [[Code History Diff View]]

[[Back to Home|Home]]
