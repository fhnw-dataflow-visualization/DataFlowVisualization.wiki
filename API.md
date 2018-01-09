Welcome to the API documentation

# Content
* Input
* Config
* Graph

# Input
As input is a *.json file used. 
This file conrains two array: `nodes` and `edges`.
## Tooltip
Every object can have an attribute `attr` to show information in a tooltip as key-value pair.
### Link
Use a key `link` and an object containing 2 attributes `url` and `text` as key.
* `url` points to your target
* `text` is the link-text shown in the tooltip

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

### Groups
Groups are nodes with an attribute `children` containing all child-nodes as an array.
Using groups means using a compound graph.

## Edges
An edge is a node-node edge and must have fallowing attributes:
* `id` identifier of this edge (must be unique inside edges)
* `from` id of the start node
* `to` id of the end node

### Multi edges
An edge can have an attribute `ports` this is used for port-port edges instead of node-node edges.
There can be multiple port-port edges in single node-node edge.
A port-port edge must have fallowing attributes:
* `out` output port id of the node specified in `edge.from`
* `in` input port id of the node specified in `edge.to`

## Example
```
example.json
{
  "nodes": [
    {
      "name": "START",
      "id": 0,
      "out": {
        "0": {
          "attr": {
            "name": "Output 0"
          }
        },
        "1": {
          "attr": {
            "name": "Output 1"
          }
        }
      },
      "attr": {
        "link": {
          "url": "hello.html",
          "text": "example"
        },
        "a": "A",
        "b": "B"
      }
    },
    {
      "name": "END",
      "id": 1,
      "in": {
        "0": {
          "attr": {
            "name": "Input 0"
          }
        },
        "1": {
          "attr": {
            "name": "Input 1"
          }
        }
      }
    }
  ],
  "edges": [
    {
      "id": 0,
      "from": 0,
      "to": 1,
      "ports": [
        {
          "out": 0,
          "in": 0,
          "attr": {
            "name": "0.0 - 1.0",
            "data": "Path-to-data-file"
          }
        },
        {
          "out": 1,
          "in": 1
        }
      ]
    }
  ]
}
```

# Config


# Graph