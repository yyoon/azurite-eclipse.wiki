## Handling Semantic Conflicts

The issue of [[Regional Conflicts|Handling Regional Conflicts]] is already discussed, but there are other types of conflicts pertaining to code editors: _semantic conflicts_. A semantic conflict can occur when a set of edit operations are semantically related to each other in the code. Let's think about the following scenario.

> An edit operation changes a method from `foo()` to `bar()` in the method definition, and two other edit operations make the same changes in two different call-sites of the method.

In this scenario, selectively undoing only one of the three operations would not cause any regional conflicts because the changes were made in three totally different locations. However, because they are semantically related, undoing only one of these changes would result in an inconsistent code containing compile errors and thus could be considered to be semantic conflicts.

We plan to further investigate what types of semantic conflicts exist and how to detect and resolve each type.


## Dealing with the "Move" operation

Azurite's current selective undo mechanism does not treat _move_ as a primitive operation (the primitive operations are _insert_, _delete_, and _replace_, respectively). Since the current mechanism simply treats the move as separate delete and insert operations, when a block of code is moved from one place to another, the code looses the fine-grained history in the new location, which may not be desirable. The issue of move operations and the meaning of selective undo with a move operation will be investigated.


## Scaling Azurite

As it stands now, Azurite has not been tested with really large edit histories in actual project environments. We propose to increase the ability of Azurite to scale to enterprise-size projects in the following ways.

1. We will optimize the data structures and algorithms for managing edit history information.
2. The [[Timeline View]] will be enhanced to be able to handle large edit histories, by applying semantic zooming and coalescing the edits for the same task or those related to a working set when zoomed out.


***

* Prev: [[Known Issues]]

[[Back to Home|Home]]
