# Zones of influence

Territory computed from pins: gangs, armies, guilds, faiths. Switch **Edit map**
on.

| Action                  | How                                                           |
| ----------------------- | ------------------------------------------------------------- |
| New zone                | The **+** beside **Influence**                                |
| New faction             | **New faction**                                               |
| Set the scale           | **Calibrate scale**: click two points and type their distance |
| Place pins of a faction | The **⊕** beside it, then click the map; `Esc` ends           |
| Move a pin              | Drag it; the borders follow                                   |
| Remove a pin            | Right click it, or select it and press `Delete`               |
| Radius of one pin       | On the pin's page                                             |

A new zone is the Gamemaster's until shared. Every player can switch zones and
factions on and off.

![A zone, a scale, two factions and their pins](img/influence.gif)

## Mode

| Mode             | Territory                                                              |
| ---------------- | ---------------------------------------------------------------------- |
| Radius           | Each pin reaches a circle; factions overlap                            |
| Voronoi          | The whole map goes to the nearest pin; no scale needed                 |
| Radius + Voronoi | Borders between neighbours, cut at each pin's radius. A stronger pin pushes the border and can swallow a weak one |

## Shading

| Shading           | Look                                                                  |
| ----------------- | --------------------------------------------------------------------- |
| Gradient          | Strongest at the pin, thinning to its reach; overlapping colours blend |
| Flat with borders | Even colour with borders; contested ground is hatched                 |

With a radius, **contested ground** (where two factions both reach) shows both
factions, or the holder only. The module settings give the default mode, overlap
and shading; a zone may set its own.

## Hidden pins

When a player sees some pins of a zone and not others, the hidden ones still
**shape what the player sees**: borders stop at the hidden rival and contested
colours thin, with nothing of the rival shown. The statistics call that ground
**Unknown**. A zone may instead let hidden pins **count for nothing** to players,
who then see each shared pin's full reach.

## Keep inside

On a pin's page, **Keep inside** stops its influence at the border of the limit of
the chosen type that holds the pin. Flat shapes ignore the holes of a limit.

## Barriers

Routes and limits can stand against influence, see
[Limits and routes](Limits-and-Routes). Influence goes straight from its pin: what
lies behind a barrier is weakened, and it does not flow around. A limit as a
barrier acts on whatever crosses its border, either way. Barriers act on the map,
the values and the statistics, also for players who cannot see the route or limit.
A flat zone with a barrier is drawn in even colours without borders. While
editing, barriers show as red dashes.
