Welcome to the API documentation

# Content
* Input
* Config
* Graph

# Input
As input is a *.json file used. 
This file conrains two array: `nodes` and `edges`.
## attr
Every object can have an attribute `attr` to show information in a tooltip as key-value pair.

## Nodes
A node must have fallowing attributes:

* `name` name of a node
* `id` identifier of a node (must be unique inside nodes)

Here are the optional attributes:

* `color` color of a node
* `in` input port set of a node
* `out` output port set of a node

### Ports
Use ports as input or output of a node.
Use id of a port as key in a set and an object as value.


