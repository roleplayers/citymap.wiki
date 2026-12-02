# Blocks and passages

One description is not enough for a district, a faction or a road. **Blocks** give
an entry more text, each of a **kind**, each with its own audience. **Passages**
are the parts of a text you move between them. All of it is for the Gamemaster, in
**Edit entry** or by right click in the reader.

## Blocks

A block is a page of the entry's journal made for that entry. **Add a block** (in
**Edit entry**) offers the kinds that fit the entry: a pin of influence has Goals,
a route has Dangers, and so on.

Kinds: History, Curiosities, NPCs, Rumours, Services, Dangers, Travel notes,
Objectives, Missions, Hooks, Goals, Methods, Relationships, Resources, Campaign
notes.

- A block shows only when it has content (the Gamemaster also sees empty ones to
  fill them).
- Each block has its own audience: everyone, the Gamemaster, or chosen players.
  That is the page's own ownership, so a block a player may not read leaves no
  trace. Campaign notes, goals, methods, relationships, resources and hooks start
  as Gamemaster-only.
- In a journal the module made for the entry, a page named for a kind is a block
  too. The other pages of a journal you already had are **not** blocks: they belong
  to that journal and may serve many places.

## Moving passages

In the reader, as Gamemaster, **right click** a paragraph, or words selected in
it, in a description or a block:

| Item | What it does |
| ---- | ------------ |
| **Make GM note** | Wraps it in Foundry's secret block; players read the text without it. **Make visible to players** opens it again. |
| **Move to** | Takes it to the block of a kind (made if missing), or to the description. |
| **Turn into a fact** | Makes facts of its "Label: value" lines, the rest under "Note". Starts hidden. |
| **Link what it names** | Makes links of the actors, journals and scenes it mentions. Starts hidden. |
| **Delete** | Removes it. |

Each action is written to the journal pages at once, and **Undo** (on the message
that appears) takes it back whole: text, created page, facts and links.

Good to know:

- A secret holds whole paragraphs, so hiding words in the middle of a paragraph
  cuts it into three: before, hidden, after.
- Words are cut out of a plain paragraph, also across bold or italic. A selection
  that cuts inside a link, or lies in a list, table or heading, acts on the whole
  element, and the message says so.
- The menu works on a description of the entry's own. For a description borrowed
  from a linked journal, first use **Make the journal its description**.
- If the passage cannot be found in the text, nothing changes.

![Right-click passages: move words to History, make a GM note, undo](img/passages.gif)

## Sorting the text

On a page with a description of its own, **Sort the text** (Edit entry) cuts the
text at its headings and lists the sections. For each, choose:

- **Visible to players**
- **Gamemaster only** (Foundry's secret block)
- **Move to Facts**: lines like `Owner: Mara` become label and value; other lines go
  under the section's title
- **Move to Links**: the actors, journals and scenes the section names

The module suggests a choice for each section. Facts and links start hidden. The
change is written to the journal page itself; **Undo** brings text, facts and
links back.

![Sort the text at its headings](img/sort.gif)
