# List of Macros:
## Relationships and Boundaries
All default relationships are encrypted! For non-encrypted connections us the `Rel_NE()` class.
An **Alias** is an unique identifier within the document and must be defined for all objects.
* **Rel(<From_alias>, <To_alias>, "<Label>", "<Technology>")**
  This relationship is the default encrypted connection class to connect two objects.
* **Rel_NE(<From_alias>, <To_alias>, "<Label>", "<Technology>")**
  This relationship is defined for **non-encrypted** connections! It will be show in red.
* **Boundary(<alias>, "<Label>", <"type">){ <...> }**
  A normal boundary to combine multiple objects. One Boundary can contain multiple other boundaries.
  The `type` property is optional.

***

## Objects
