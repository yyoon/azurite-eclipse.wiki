# Timeline View


## Opening the Timeline View

Timeline view is the most basic user interface where users can see the code edit history and interact with the history. To open the timeline view, click "Azurite -> Timeline View -> Open Timeline".

![](http://www.cs.cmu.edu/~azurite/images/open-timeline-03.png)

The resulting screen would look like below. The timeline visualization is shown at the bottom.

![](http://www.cs.cmu.edu/~azurite/images/azurite-02.png)


## Meaning of the Colored Rectangles

Whenever an edit operation (insertion, deletion, or replacement) is performed in the code editor, a rectangle representing that edit is added at the end of the timeline. Insert, Delete, and Replace operations are color-coded as green, red, and blue, respectively.

* Green: Insertions
* Red: Deletions
* Blue: Replacements
* Dim Green: Insertions resulting from external file changes
* Dim Red: Deletions resulting from external file changes


## File Rows

Each row in the timeline view corresponds with each source file being edited in the code editor.
Each rectangle belongs to one of the rows, indicating where the edit was performed.

## Location & Size of Each Rectangle

The horizontal location and width of a rectangle represents the time and duration of the edit performed. Similarly, the vertical location and height of a rectangle within the row represents the relative location of the edit within the file. There is a minimum width and height of a rectangle so that users can easily identify or select even small edits.
