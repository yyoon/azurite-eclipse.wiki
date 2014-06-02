## Overview

In Azurite, you can view the fine-grained code edit history in the [[Timeline view]].
More importantly, you can interact with the edit history by selecting some of the previous edits and invoking commands such as [Selective Undo](#selective-undo).

Azurite provides several selection mechanisms, which are described in detail below.

Most Azurite commands are grouped by the selection mechanism on which they operate.



## Rectangle Selection in the Timeline View

In the [[Timeline View]], one or more rectangles can be selected. The selected rectangles are indicated by yellow outlines around them. The selection can span across multiple files, and the selected rectangles do not need to be contiguous.

![](http://www.cs.cmu.edu/~azurite/images/rect-selection01.png)

Rectangles can be selected in a variety of ways.
Rectangles (or edit operations) can be selected manually by clicking the rectangles (⌘+Click or Ctrl+Click to toggle selection), or by dragging an area in the timeline. Alternatively, rectangles can be selected as a result of [Select Corresponding Rectangles](#select-corresponding-rectangles) command, or [[History Search]] command.

Once some rectangles are selected, you can invoke a number of commands.

![](http://www.cs.cmu.edu/~azurite/images/menu-selected-rects.png)

![](http://www.cs.cmu.edu/~azurite/images/toolbar-selected-rects.png)

These menus are enabled only when there are one or more selected rectangles in the [[Timeline View]].


### Selective Undo

Undoes only the currently selected edits, while keeping the other edits unchanged.

This is the most essential feature of Azurite. All the other undo commands provided by Azurite uses this selective undo mechanism under the hood. Azurite's selective undo has the following benefits over the regular undo command.

* **Keep the desired edits**  
  By definition, selective undo can undo only some of the edits, without necessarily undoing some other intermixed edits that you want to retain.

* **Never lose any history**  
  When using the regular undo command, you lose all the undone edits immediately after you make some new edits after undoing one or more times. In contrast, Azurite's edit history keeps ALL the edits (even the undo commands), and you never lose any of the previously entered code.

* **Multi-file undo**  
  Since the rectangle selection can span across multiple files, you can undo multiple edits across multiple source files at once.


### Jump to the Code

This command is enabled only when there is exactly one rectangle selected. When invoked, it opens up the source file in the Eclipse code editor (if is't not open already), and moves the cursor to the location where the edit was performed.

***

* Prev: [[Timeline View]]
* Next: [[Code History Diff View]]

[[Back to Home|Home]]
