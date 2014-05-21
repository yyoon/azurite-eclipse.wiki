## Overview

In Azurite, you can view the fine-grained code edit history in the [[Timeline view]].
More importantly, you can interact with the edit history by selecting some of the previous edits and invoking commands such as [Selective Undo](#selective-undo).

Azurite provides several selection mechanisms, which are described in detail below.

Most Azurite commands are grouped by the selection mechanism on which they operate.


## Code Selection in the Editor

Some part of code can be selected within the Eclipse code editor, which programmers naturally do, for example when copying or deleting a block of code.

![](http://www.cs.cmu.edu/~azurite/images/code-selection01.png)

Although this selection mechanism itself is not a new feature, Azurite provides a number of commands that operate on the currently selected code in the editor.

**Main menu:**  
![](http://www.cs.cmu.edu/~azurite/images/menu-selected-code.png)

**Timeline toolbar:**  
![](http://www.cs.cmu.edu/~azurite/images/toolbar-selected-code.png)

**Editor context menu (right-click on the code editor):**
![](http://www.cs.cmu.edu/~azurite/images/context-menu.png)

These menus are enabled only if there is some code selected in the active code editor.


### Select Corresponding Rectangles

This command searches through the history for all the edit operations performed on the currently selected region of code. The resulting rectangles are highlighted on the Timeline view.

![](http://www.cs.cmu.edu/~azurite/images/code-selection02.png)

With the resulting rectangle selection, you can invoke other commands that operate on the selected rectangles, such as [Selective Undo](#selective-undo).


### Undo Everything in Region

This command undoes all the edits performed on the selected region of code, which is a shortcut for [Select Corresponding Rectangles](#select-corresponding-rectangles) followed by [Selective Undo](#selective-undo).

This undo command is a form of [Selective Undo](#selective-undo), because it does NOT undo the other edits performed outside the selected region. This is a **significant benefit over the traditional undo command (^Z)**, which can only undo all the intermixed edits together, in reverse chronological order.

The resulting changes from this undo command are also added to the end of the history, so that this undo command can also be undone in the future, if needed.


### Stepwise Undo in Region

**Shortcut Key: (⌥⇧⌘Z on Mac, Ctrl+Alt+Shift+Z on Others)**

Similar to the previous command, this command undoes the edits performed on the selected region of code, one edit at a time. You can select a region of code, invoke this command one or more times until the selected code gets back to the desired version.

Although it can be invoked from the menu, it is intended to be used with the shortcut key.


### Launch Code History Diff

This command launches a [[Code History Diff View]], where you can see the fine-grained evolution history in a side-by-side diff panel. See [[Code History Diff View]] for more details.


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
