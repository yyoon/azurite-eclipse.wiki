## Overview

When invoking selective undo on some of the past edits, there can be regional conflicts among the edit operations. A _regional conflict_ can occur when the region of a later edit overlaps the region of the earlier edit which the user wants to selectively undo. When there is a regional conflict among the edit operations, the result of a selective undo may not be well defined.

To illustrate this point, consider the following example.

1. An edit operation *e<sub>1</sub>* changes the code from `myFontSize = 12;` to `myRectangleSize = 12;`
2. Some time later, another operation *e<sub>2</sub>* changes it to `myRegionArea = 12;`

This is an example of regional conflict because the affected ranges of the two operations are overlapping and the `Rectangle` text inserted by *e<sub>1</sub>* is only partially available in the current code. Suppose that you selected *e<sub>1</sub>* from the timeline and invoked [[Selective Undo|Code Selection#selective-undo]]. In this case, it is not clear what the result of selective undoing operation *e<sub>1</sub>* alone should be. There are multiple candidates:

1. Selectively undo *e<sub>1</sub>* while leaving in the parts changed by *e<sub>2</sub>*, resulting in `myFontgionArea = 12;`
2. Also undo the conflicting operation *e<sub>2</sub>* and revert the code to the way it was before operation *e<sub>1</sub>* was performed, resulting in `myFontSize = 12`
3. Tell you that there is a regional conflict and do not allow the selective undo, so the code stays as `myRegionArea = 12`

Unfortunately, since it is not entirely clear what you want, it would not be appropriate for the system to choose arbitrarily without asking you. Therefore, when faced this situation, Azurite will provide you with these three options and ask you to choose what you want.

Note that there is no ambiguity when *e<sub>1</sub>* and *e<sub>2</sub>* are selected together and undone. In other words, Azurite can automatically handle regional conflicts among the selected rectangles. The problem occurs only when there is some selected rectangles that conflicts with not-selected rectangles.


## User Interfaces for Handling Regional Conflicts

There are **two** situations where you might encounter a regional conflict resolution interface.

1. When using the [[Selective Undo|Rectangle Selection#selective-undo]] command directly.

![](http://www.cs.cmu.edu/~azurite/images/conflict-resolution01.png)

2. When using the [[Interactive Selective Undo]]

![](http://www.cs.cmu.edu/~azurite/images/conflict-resolution02.png)



## Does this happen a lot in practice?

No. Many of the Azurite features are designed in a way that it minimizes the occurrence of regional conflicts. For instance, when you are using the [[Code History Diff View]] or [[Undo In Region]] commands, you will never see the regional conflict resolution dialog.

Also, often the rectangle selection comes from some search command (e.g., [[Select Corresponding Rectangles|Code Selection#select-corresponding-rectangles]]), and there would not be any regional conflicts when undoing. The regional conflict resolution dialog is provided for the sake of completeness.

***

* Prev: [[Reading the Previous Logs]]
* Next: [[Example Use Cases]]

[[Back to Home|Home]]
