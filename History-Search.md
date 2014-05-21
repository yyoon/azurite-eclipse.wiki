## History Search

Azurite supports _History Search_, which allows you to easily search through the code edit history and select multiple rectangles at once. The History Search menu can be found under "Azurite" menu.

![](http://www.cs.cmu.edu/~azurite/images/menu-history-search.png)

![](http://www.cs.cmu.edu/~azurite/images/history-search-mac.png)

Using this dialog, you can search for all edits that were performed during a time interval where a certain code (or text) existed in the source file.

Note that the searched-for text does not necessarily have to exist now in the code, so this is not the same as searching the current code base for the text. That is, you can even search for some deleted code through the history. For example, you can search for `DrawRectangle` when the code now says `PaintRectangle` and an operation is "replace `Draw` with `Paint`".


***

* Prev: [[Code History Diff View]]
* Next: [[Undo In Region]]

[[Back to Home|Home]]
