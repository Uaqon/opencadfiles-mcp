# OpenCADFiles MCP: CAD blocks for Claude and ChatGPT

Ask your AI assistant for a CAD block in plain words. It searches the [OpenCADFiles](https://opencadfiles.com/) archive, shows you the drawings and gives you a DWG download link. If you need your own size, it draws the block for you.

```
https://opencadfiles.com/mcp
```

It is a remote MCP server, so there is nothing to install or host. You sign in with your OpenCADFiles account.

![An empty room in plan, and the same room after an AI assistant placed a sofa and a coffee table from the archive](images/ai-placed-sofa-plan.webp)

*An empty room, and the same DWG after Claude Code placed a sofa and a coffee table from the archive. In this test the blocks were already downloaded and Claude ran an AutoCAD script. [How it was done](https://opencadfiles.com/ai-cad-workflow/)*

## What you can ask

- "Find a three-seat sofa in plan, 2150 to 2300 mm wide."
- "Show me five drywall partition details."
- "Make a sliding wardrobe, 1800 mm wide and 600 mm deep."
- "Put the second one into my drawing." (needs the AutoCAD plugin, see below)

## Connect

**Claude (web and desktop):** open [your connectors](https://claude.ai/customize/connectors/yours), add a custom connector and paste `https://opencadfiles.com/mcp`. Sign in when asked.

**Claude Code:**

```
claude mcp add --transport http opencadfiles https://opencadfiles.com/mcp
```

Then run `/mcp` in Claude Code to sign in.

**ChatGPT:** add the same address as a custom connector, if your plan allows custom connectors.

Other MCP clients, such as Cursor, cannot sign in yet. If you want one added, [open an issue](../../issues) and say which.

## Tools

| Tool | What it does |
|---|---|
| `search_archive` | Finds blocks and finished drawings by object, view and size |
| `show_drawings` | Shows up to 12 drawings in one picture |
| `get_download_links` | Makes download links that work for one hour |
| `search_block_maker` | Lists blocks that can be drawn to your size |
| `make_block` | Draws a block with your sizes and returns a 3D picture |
| `place_in_autocad` | Puts drawings into the drawing open in your AutoCAD |

`place_in_autocad` needs our free plugin, which runs in the full AutoCAD 2021 to 2027 on Windows (not AutoCAD LT or Mac). You can download it from your [account page](https://opencadfiles.com/account/).

## What is in the archive

- 24,708 CAD blocks: furniture, kitchens, bathrooms, doors, windows, stairs, people, trees, vehicles
- 2,591 ready drawings: floor plans, construction details, layouts, templates

Archive files are DWG. Blocks made to your size come as DXF, which AutoCAD opens directly.

## Free and paid

Searching and looking at drawings is free with an account. A free account can download one archive drawing a day, and part of the made-to-size blocks. [Premium](https://opencadfiles.com/premium/) opens everything with unlimited downloads; fair use applies.

There is also a [free library](https://opencadfiles.com/) of DWG blocks that needs no account and no AI.

## Good to know

- The connector can search, show, make links and, if you ask, add a drawing to your open AutoCAD file. It does not change or delete what is already in your drawing.
- Check the size of a block after you insert it. Each drawing shows its unit, and says so where the unit is not confirmed.
- You can use the drawings in personal and commercial projects. Reselling or sharing the files, bulk downloading and AI training are not allowed. See the [CAD File License](https://opencadfiles.com/cad-file-license/).

This repository holds the documentation. The server code and the drawings are not in it.

Questions or a missing block? [Open an issue](../../issues) or write to contact@opencadfiles.com.
