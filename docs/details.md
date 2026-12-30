# SupaBaseFolder, in detail

[Back to the front page](../README.md)

## Look inside

```
~/Backend/
└── Test/                 one folder per project
    ├── events.xlsx       a table, for Excel
    ├── sponsors.json     a table, for VS Code
    ├── members.xlsx      you pick the format for each one
    └── _schema.md        every table, column and rule, written for an AI agent
```

Open these with whatever you like: Excel, VS Code, the table window that comes with the app, or an AI agent.

## Press save

```diff
  // the events table, if you pick JSON
  { "id": 4, "title": "Hack night",
-   "capacity": 40 }
+   "capacity": 60 }
```

```mermaid
flowchart LR
  save["You save the file"] --> big{"Deletes over 5 rows,<br/>or drops a column?"}
  big -- no --> db[("Supabase")]
  big -- yes --> wait["Waits for you to confirm"] --> db
  db -- "something else changed it" --> file["The file updates itself"]
```

Every row it overwrites or deletes is logged, and one click brings it back.

<img src="menu-bar.png" width="330" align="right" alt="The menu bar window. One table is synced, one row was rejected, and one save is waiting because it would delete 7 rows">

**The menu bar tells you what needs you.** Here one table is synced, one has a bad row, one save is waiting because it would delete 7 rows, and one project is offline with 2 changes queued.

**Excel is open?** Incoming changes wait until you close the file, so it never writes over what you haven't saved.

**No internet?** Saves queue up and go out when you're back.

**Two people changed the same row?** The newer edit wins, going by the table's `updated_at` column. Without that column, your file wins. The other version goes to the log. Different rows never conflict.

**Something got stuck?** It gives up on that table after 2 minutes and flags it. The rest keep syncing.

<br clear="right">

Changes from Supabase arrive live, or within 30 seconds for tables that aren't in the Realtime publication.

## No Excel? There's a window for that

![The table window: projects and tables on the left, the events table in the middle, and a details panel for the selected row](table-window.png)

Click **Open** next to any table. Checkboxes are checkboxes and dates are readable. Double-click a cell to edit it, or pick a row to see every column.

- **⌘N** adds a row, **⌫** deletes one (it asks first), **⌘F** searches and **↑ ↓** move between rows.
- Mistakes get a plain answer, like `Row 3, capacity: "lots" is not a number`.
- It saves the table's own file, so the same checks and delete guard apply.
- The gear changes the layout, and whether **Open** in the menu bar uses this window or Excel and VS Code. It follows your Mac's light or dark mode.

## JSON without the braces

![A bakery's website copy open as a tree: the headline, menu items with prices, opening hours and FAQ](json-tree.png)

If your site keeps its copy in one big JSON column, it opens as a tree. Text, numbers and switches edit in place, lists have **+ Add**, and the names are your JSON's own keys. **Edit as raw JSON** is there when you want it.

## Handing the folder to an AI

`_schema.md` tells an agent what every table and column is, so it can edit the files correctly. If you'd like to check its work first, right-click the menu bar icon › **Require approval** and tick the project. Now every save waits until you click **Confirm and sync**, with a line saying what would change, like "1 new, 2 edited".

The agent can't turn that off. The setting lives outside the folder, and the folder's own config (`"approve": true` in `.sync/config.json`) can only switch it on. Thanks to u/poc-detektd for spotting that a flag inside the agent's folder could be flipped by a poisoned row.

## Before you ask

**Is it safe on a real project?** It was built for one. Still, a secret key has full access, so only add it on your own Mac. Keys are encrypted with macOS `safeStorage` and never written into `~/Backend`.

**Why not the publishable key?** It can't read your schema, and the app needs that to know your tables and column types.

**Intel Mac or Windows?** The download is for Apple Silicon. On an Intel Mac, run it from source. Windows isn't supported.

## Run it from source

```sh
npm install
npm start          # the menu bar icon appears; click it, then "Add a project"
npm test
npm run package    # builds dist/SupaBaseFolder-darwin-arm64/SupaBaseFolder.app
npx electron scripts/screenshot.js   # retakes the pictures above
```

Next up is [v2](superpowers/specs/2026-09-23-control-supabase-design.md): making tables from files, a SQL inbox for agents, auth users, storage buckets and new projects. Anything that destroys data will wait for a person.

Built with Electron, supabase-js and SheetJS. [MIT licensed](../LICENSE).
