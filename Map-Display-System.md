# Map UI / Rendering

## Overview

The Map Display System is the UI implementation of [Map Graph System](https://github.com/UQcsse3200/2026-studio-3/wiki/Map-Graph-System) to show the player their progress on the game and allow for planning of routes.

The UI is centred around 'MapDisplay' class which creates a `Group` of UI elements including a 'ScrollPane', and 'Image' that render the background, Nodes and line connection. Based on the 'NodeState' and 'RoomType' from 'MapGraph' System the node's will change their Images (see Map Graph System for more information on States). Lines are drawn between Nodes if they are deemmed to have a connection as defined in 'RoomDistributionConfig'.

To create a `MapDisplay` you need to pass a `MapGraph` as a argument.

## Adding UI elements to the Group
* The background is added first to ensure it sits at the bottom so all proceeding elements are above. `addBackground()` creates a new Image and sets the size to be the size of the window and then adds the background as an `Actor` to the `Group`. 
* Nodes are then Added with `addNodes()` which iterates through the list of Nodes and creates a `MapNodeActor` and attachs the node to the `MapInputHandler` for each node. The position of each Node is calculated in `getNodeX()` and `getNodeY()', the position is also stored to position the `MapConnectionGroup` on the Nodes.
* The Connections are added by iterating over each node and then iterating over each connection the node has given by `node.getConnections()` (given in `MapNode` class. The Vector2 start is the current node being iterated on's position, and Vector2 end is the current connection being iterated. if the end is not null it creates a `MapConnectionGroup` which handles calculating the length and angle required to draw line between the nodes.
* To ensure the Connections are behind the `MapNodeActor`'s all the MapNodeActors are then sent to the front of the UI. This is done since Connections are dependant on `addNodes()` to run first so it can't be added second.

