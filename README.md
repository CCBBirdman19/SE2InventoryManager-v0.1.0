 ## SE2InventoryManager v0.1.0

    Isy-style automated inventory management plugin for **Space Engineers 2** (retail Steam build `4.0.0.3169`).

    > **Before you run it:** This is an unofficial prototype plugin, not part of the game. Plugins run in-process inside Space Engineers 2 with the same PC access as any program you launch and are not
    signed. Only run it if you trust the source, and back up any saves you care about first.

    ### Features
    - **Production pulling & `[Unload]`:** Automatically empties assembler/smelter outputs (and any block tagged `[Unload]`) into cargo containers on connected conveyor networks.
    - **Tag-based cargo sorting & stack consolidation:** Rename cargo containers with tags such as `[Ore]`, `[Material]` / `[Ingot]`, `[Component]`, `[Item]` / `[Tool]` / `[Ammo]`, `[Consumable]` /
    `[Bottle]`, `[Datapad]`, `[Schematic]`, `[All]` / `[Overflow]`, or item-name filters (e.g. `[Steel]`, `[Iron]`). Supports priority tags (`[P1]`–`[P9]`) and `[Locked]` / `[Ignore]` opt-out.
    - **`[Inventory]` LCD summaries:** Add `[Inventory]` (or `[Inventory:Ore]`, `[Inventory:Component]`, etc.) to an LCD panel name for a live Markdown readout of cargo capacity, item totals, and autocraft
    status.
    - **Autocrafting (`[Autocraft]` LCD & `inventory-config.json`):** Add `[Autocraft]` to an LCD panel name to auto-populate craftable items (`= 0`); raise any number above `0` (e.g. `Steel Plate = 100`)
    to queue deficits on working assemblers/smelters when inputs are available.

    ### Controls (rebindable via `keys.json`)
    - **`Numpad5`** — Toggle automatic inventory management ON / PAUSED (`toggle`)
    - **`Numpad6`** — Run an immediate sort, LCD, and autocraft pass (`sort_now`)

    ### How to run
    1. Download **`SE2InventoryManager_v0.1.0.zip`** below and unzip it anywhere.
    2. Double-click **`launch.cmd`** (finds your Steam Space Engineers 2 install and launches it with the plugin).
       - *Alternative:* add `-plugins:"C:\full\path\to\SE2InventoryManager.dll"` to Space Engineers 2 Steam Launch Options.
    3. Load a **single-player** world.

    ### Known limits
    - Single-player only (uses the in-process server session).
    - Built against Space Engineers 2 `4.0.0.3169` (Steam). Future game updates may disable features or require a rebuild.
