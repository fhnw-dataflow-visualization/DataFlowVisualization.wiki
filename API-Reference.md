Welcome to the API documentation

# Content
* [Input](#input)
   * [Tooltip](#tooltip)
      * [Link](#link)
   * [Nodes](#nodes)
      * [Ports](#ports)
   * [Edges](#edges)
      * [Port-port edges](#port-port-edges)
   * [Compound](#compound)
   * [Example](#example)
* [Config](#config)
   * [Zoom](#zoom)
   * [Level of detail](#level-of-detail)
   * [Nodes](#nodes-1)
   * [Drawing](#drawing)
   * [Example](#example-1)
* [Graph](#graph)
   * [Constructor](#constructor)
   * [Methods](#methods)

# Input
As input is a *.json file used. 
This file conrains two array: `nodes` and `edges` and optional a compound structure `compound`.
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
* `in` input port set of a node, each port must be an object
* `out` output port set of a node, each port must be an object

### Ports
Ports are inputs or outputs of nodes. If ports are specified, then the graph is known as a port-graph.

## Edges
An edge is a node-node edge and must have fallowing attributes:
* `id` identifier of this edge (must be unique inside edges)
* `from` id of the start node
* `to` id of the end node

Optional attribute:
* `ports` array of port-port edges

### Port-port edges
A port-port edge connects two ports of different nodes. There can be specified multiple port-port edges between the same nodes, but different ports.
It must have fallowing attributes:
* `out` output port id of the node specified in `edge.from`
* `in` input port id of the node specified in `edge.to`

## Compound
Used to group nodes. If a compound structure is specified, then the graph is known as a compound-graph. Each compound element contains 2 attributes:
* `group` node id of the group (except root element)
* `nodes` array of all node ids in the above defined group

And an optional attribute `children` if the compound element contains some sub compound elements.

## Example
```
example.json
{
  "nodes": [
    {
      "name": "Start",
      "id": 0,
      "out": {
        "0": {
          "attr": {
            "name": "Output 0.0"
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
      "name": "map",
      "id": 1,
      "in": {
        "0": {}
      },
      "out": {
        "0": {},
        "1": {}
      }
    },
    {
      "name": "A",
      "id": 2,
      "in": {
        "0": {}
      },
      "out": {
        "0": {}
      }
    },
    {
      "name": "B",
      "id": 3,
      "in": {
        "0": {}
      },
      "out": {
        "0": {}
      }
    },
    {
      "name": "reduce",
      "id": 4,
      "in": {
        "0": {},
        "1": {}
      },
      "out": {
        "0": {}
      }
    },
    {
      "name": "END",
      "id": 5,
      "in": {
        "0": {}
      }
    },
    {
      "name": "group",
      "id": 11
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
          "in": 0
        }
      ]
    },
    {
      "id": 1,
      "from": 1,
      "to": 2,
      "ports": [
        {
          "out": 0,
          "in": 0
        }
      ]
    },
    {
      "id": 2,
      "from": 1,
      "to": 3,
      "ports": [
        {
          "out": 1,
          "in": 0
        }
      ]
    },
    {
      "id": 3,
      "from": 2,
      "to": 4,
      "ports": [
        {
          "out": 0,
          "in": 0
        }
      ]
    },
    {
      "id": 4,
      "from": 3,
      "to": 4,
      "ports": [
        {
          "out": 0,
          "in": 1
        }
      ]
    },
    {
      "id": 5,
      "from": 4,
      "to": 5,
      "ports": [
        {
          "out": 0,
          "in": 0
        }
      ]
    }
  ],
  "compound": {
    "nodes": [0, 5],
    "children": [
      {
        "group": 11,
        "nodes": [1, 2, 3, 4]
      }
    ]
  }
}
```

# Config
The config object is optional to specify the graph. If no config object is defines a default config will be used:
```
{
    zoom: [0.1, 2],
    node: {
        width: 125,
        height: 40
    }
}
```
The config object can have fallowing optional atrributes:
* `zoom` enables zoom and sets configuration
* `log` enables logging
* `lod` start level of detail
* `nodes`
   * `width` width of node
   * `height` height of node
* `port` enables ports, port-port edges (multiedges)
   * `width` width of port
   * `height` height of port
* `map` enables minimap in the bottom-left corner
   * `width` width of minimap
   * `height` height of minimap
* `drawing` enables overwriting of rendering methods
   * `drawNode` overwrites the drawNode method
   * `drawGroup` overwrites the drawGroup method
   * `drawPorts` overwrites the drawPorts method
   * `drawNodeEdge` overwrites the drawNodeEdge method
   * `drawPortEdge` overwrites the drawPortEdge method
   * `drawMinimap` overwrites the drawMinimap method

## Zoom
Zoom contains 2 or 3 numbers. The first number is the minimum scaling factor, the last one the maximum scaling factor.
If 3 are defined then the number in the middle is the lod-threshold. If the current scaling is greater equals than the threshold then the graph will be shown in a detailed view (ports and port-port edges visible, node-node edges hidden), otherwise in a rough view (ports and port-port edges hidden, node-node edges visible).

## Level of detail
Used for different views in a port-graph. The lod has 2 states:
* `0` Only nodes and node-node edges will be shown
* `1` Nodes, ports and port-port edges will be shown

## Nodes
if node is not defined a default node config will be used:
```
{
    width: 125,
    height: 40
}
```

## Drawing
Overrides the drawing methods of the renderer.

| function | return | description |
|---|---|---|
| `drawNode(root, node)` | `void` | Custom node drawing algorithm. `root` is the DOM element root, `node` the current node object. |
| `drawGroup(root, group)` | `element` |  Custom group drawing algorithm. `root` is the DOM element root, `group` the current group object as node. Returns a svg element to append group functions. |
| `drawPorts(root, node)` | `void` |  Custom ports drawing algorithm. `root` is the DOM element root, `node` the current node object containing the port objects. |
| `drawNodeEdge(root, edge)` | `void` |  Custom node-node edge drawing algorithm. `root` is the DOM element root, `edge` the current edge object. |
| `drawPortEdge(root, edge)` | `void` | Custom port-port edge drawing algorithm. `root` is the DOM element root, `edge` the current edge object containing the port-port edge objects. |
| `drawMinimap(vis, mapSvg, transf)` | `rect` | Custom minimap drawing algorithm. `vis` is an object containing all visible node-IDs `vis.nodes` and edge-IDs `vis.edges`, `mapSvg` is the minimap svg element, `transf` the transformation string to translate and scale the entire graph into the minimap svg. Returns a svg rect to transform by user input. |

## Example
```
{
    zoom: [0.1, 1, 2],
    log: true,
    node: {
        width: 125,
        height: 40,
    },
    port: {
        width: 10,
        height: 7,
    },
    map: {
        width: 200,
        height: 200,
    },
}
```

# Graph
## Constructor
| function | return | description |
|---|---|---|
| `Graph(data, config)` | `Graph` | Creates a new Graph using graph input data and optional config object |

## Methods:
| function | return | description |
|---|---|---|
| `getNode(id)` | `node` | Returns the node with defined id. |
| `hasNode(id)` | `boolean` | Returns `true` if the graph contains a node with defined id. |
| `countNodes()` | `number` | Returns the number of all stored nodes. |
| `getEdge(id)` | `edge` | Returns the edge with defined id. |
| `hasEdge(id)` | `boolean` | Returns `true` if the graph contains an edge with defined id. |
| `countEdge()` | `number` | Returns the number of all stored edges. |
| `isPortGraph()` | `boolean` | Returns `true` if ports are specified. |
| `isCompound()` | `boolean` | Returns `true` if the graph contains grouped nodes. |
| `getDepth()` | `number` | Returns the maximum depth level. |
| `countGroups()` | `number` | Returns the number of all groups. |
| `hasMinimap()` | `boolean` | Returns `true` if a minimap is specified. |
| `validateNode(node)` | `boolean` | Returns `true` if the node is valid. |
| `validateEdge(edge)` | `boolean` | Returns `true` if the edge is valid. |
| `layout()` | `void` | Layouts the graph, using dagre. X and y will be added to each node and port and to each edge a list of points. |
| `render()` | `void` | Renders the entire graph. |
| `modify(mod)` | `void` | Modifies the existing graph. |
