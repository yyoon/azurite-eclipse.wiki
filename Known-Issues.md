## List of known issues of Azurite

### Only tracking the changes of the currently active file

Azurite uses [[Fluorite|http://www.cs.cmu.edu/~fluorite]] as the back-end fine-grained change tracking system. One of the known issues of Fluorite is that it only tracks the changes of the currently active source file. When a currently inactive source file is changed, Fluorite detects all those changes once that file becomes active.

***

* Prev: [[Cleaning up the Log Files]]
* Next: [[Future Work]]

[[Back to Home|Home]]
