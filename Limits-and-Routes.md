# Limits and routes

Switch **Edit map** on for everything here.

## Limits

A **limit** is any boundary: a district, a kingdom, a diocese, a biome. Limits
belong to **limit types**, each switched on and off together.

| Action                      | How                                             |
| --------------------------- | ----------------------------------------------- |
| New type, or change one     | The **+** beside **Limits**, or the pencil      |
| Draw a limit                | **New limit**, click the corners, `Enter`       |
| Move a corner               | Drag a square handle                            |
| Add a corner                | Drag a small handle in the middle of an edge    |
| Remove a corner             | Right click it, or select it and press `Delete` |
| Move the whole limit        | `Shift` + drag inside it                        |
| Stop snapping to neighbours | Hold `Alt`                                      |
| Undo                        | `Ctrl` + `Z`                                    |

A limit's name sits at its centre. Under a heatmap its value shows below the name,
for the limit under the pointer or selected.

![Drawing a limit](img/limit.gif)

## Routes

A **route** is a line over the map: a road, a rail, a river, a patrol. Routes
belong to **route types**, each with a colour, solid or dashed, switched on and
off together.

| Action                      | How                                                   |
| --------------------------- | ----------------------------------------------------- |
| New type, or change one     | The **+** beside **Routes**, or the pencil            |
| Draw a route                | **New route**, click the corners, double click        |
| Take back the last corner   | `Backspace` while drawing; `Esc` cancels              |
| Move a corner               | Select the route and drag a square handle             |
| Add a corner                | Drag a small handle in the middle of a stretch        |
| Remove a corner             | Right click it, or select it and press `Delete`       |
| Move the whole route        | `Shift` + drag it                                     |
| Carry it on, turn it round  | **Extend** and **Reverse** on its page                |
| Stop snapping               | Hold `Alt` (corners snap to places and other corners) |

A first route makes a type if there is none. A new route is the Gamemaster's until
revealed.

![Drawing a route](img/route.gif)

## Barriers

A route or a limit may stand against influence: a river, a wall, a dead zone.
Choose **Barrier** on its page, or in the window of a route type for every route of
it.

| Choice        | Effect                                      |
| ------------- | ------------------------------------------- |
| Not a barrier | Nothing changes                             |
| Blocks        | Nothing gets across                         |
| Weakens       | Only the share you give gets across         |
| As its type   | A route does what its type says             |

A barrier stands against every zone, or one you choose. See
[Zones of influence](Zones-of-Influence) for how influence meets a barrier.

## Many at once

The window of a type (the pencil in the legend; **No type** has one too) lists
everything of it with who sees each. Change one, or search the list and **Set all
listed**. Changes are saved at once and `Ctrl` + `Z` takes them back. The
visibility of a type is its own: players see an item only if both allow it.
