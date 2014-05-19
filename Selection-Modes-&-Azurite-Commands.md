## Overview

In Azurite, you can view the fine-grained code edit history in the [[Timeline view]].
More importantly, you can interact with the edit history by selecting some of the previous edits and invoking commands such as _selective undo_.

Azurite provides several selection mechanisms, which are described in detail below.

Most Azurite commands are grouped by the selection mechanism on which they operate.


## Code Selection in the Editor

Some part of code can be selected within the Eclipse code editor, which programmers naturally do, for example when copying or deleting a block of code.

![](http://www.cs.cmu.edu/~azurite/images/code-selection01.png)

Although this selection mechanism itself is not a new feature, Azurite provides a number of commands that operate on the currently selected code in the editor. 

![](http://www.cs.cmu.edu/~azurite/images/menu-selected-code.png)

![](http://www.cs.cmu.edu/~azurite/images/toolbar-selected-code.png)

These menus are enabled only if there is some code selected in the active code editor.


### Select Corresponding Rectangles

This command searches through the history for all the edit operations performed on the currently selected region of code. The resulting rectangles are highlighted on the Timeline view.

![](http://www.cs.cmu.edu/~azurite/images/code-selection02.png)

With the resulting rectangle selection, you can invoke other commands that operate on the selected rectangles, such as selective undo.


### Undo Everything in Region

This command undoes all the edits performed on the selected region of code, which is a shortcut for "Select Corresponding Rectangles" and then "Selective Undo".

Note that this command does NOT undo the other edits 