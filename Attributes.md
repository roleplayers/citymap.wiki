# Attributes and heatmaps

An **attribute** is a number the map keeps: security, wealth, faith. Create it
with the **+** beside **Attributes** (Edit map). A new attribute is the
Gamemaster's until shared. Click it in the legend to draw it as a **heatmap** over
the limits.

![A Safety attribute set on a limit, drawn as a heatmap](img/attributes.gif)

## Who carries a value

Limits, zones, factions, route types, routes, places, influence pins and player
pins each choose the attributes they carry, on their page or form:

| Value     | Meaning                                 |
| --------- | --------------------------------------- |
| Inherit   | Carried, and left as what is under it   |
| Set to    | Replaces what is under it               |
| Adjust by | Adds to it, or takes from it with a "−" |

The order, weakest first: **limits**, **influence** (zone, faction, pin),
**routes** (type, route), **places and player pins**. A page shows each value and
where it comes from.

## How far a value goes

An attribute defines, and a place or player pin may change:

- **Reach:** its own page only, a radius around it (needs the map scale), or the
  whole limit holding it (of each limit type, the smallest one).
- **Several on one spot** (influence pins too): weighted average, the strongest,
  sum, the highest or the lowest. A nearer pin weighs more.

A route's page shows the average of the values along it. How far a route's value
goes reads **Own page**, **Band along it** or **Limits it crosses**.

## Reading the heatmap

A heatmap colours each limit with its own value and with what covers the whole of
it. **Shaded**, under the attribute in the legend, shows instead how the value
varies from spot to spot, with what covers only part of a limit. An attribute that
**fades with distance** gives what a pin, a place or a route changes in full at the
source only, less and less towards the edge of its reach.

Statistics on a limit's page count only what the reader may see. A player's pin
changes values only for those who see the pin; the Gamemaster's map ignores private
pins until **Count private pins** is on.
