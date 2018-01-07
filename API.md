Welcome to the API documentation

# Content
* Input
* Config
* Graph

# Input
As input is a *.json file used. 
This file conrains two array: `nodes` and `edges`.
## Node
A node must have fallowing attributes:
* `name` name of a node
* `id` identifier of a node (must be unique inside nodes) <br/>
Here are the optional attributes:
* `color` color of a node
* `in` input port set of a node
* `out` output port set of a node
* `attr` attributes to show in a tooltip as key-value pair