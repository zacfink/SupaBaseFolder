![The events table open in SupaBaseFolder, with one row selected and its details on the right](docs/table-window.png)

# SupaBaseFolder

Your Supabase tables as files on your Mac. Change a cell in Excel, press save, and it's in your database about a second later. It works the other way too.

**[Download for Mac](https://github.com/zacfink/SupaBaseFolder/releases/latest/download/SupaBaseFolder.zip)** (Apple Silicon)

```
~/Backend/Test/
├── events.xlsx       opens in Excel
├── sponsors.json     opens in VS Code
└── _schema.md        tells an AI agent what everything is
```

<img src="docs/menu-bar.png" width="300" align="right" alt="The menu bar window, with one save waiting because it would delete 7 rows">

- **Big deletes wait for you.** Anything over 5 rows needs a click.
- **Undo** any row it changed or deleted.
- **Offline?** Your saves wait, then go out.
- **No Excel?** It has its own table window.
- **Using an AI agent?** You can make every save wait for your OK.

## Start

1. Drag it to Applications and open it. Apple hasn't signed it, so allow it once in System Settings › Privacy & Security › **Open Anyway**.
2. Click the menu bar icon › **Add a project**, and paste your project URL and secret key (in Supabase › Project Settings › API Keys).
3. Open `~/Backend` and change something.

<br clear="right">

[How it handles conflicts, keys and AI agents](docs/details.md) · [MIT licensed](LICENSE)
