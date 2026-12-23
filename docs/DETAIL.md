# OpenCode classic sidebar

`dsh-opencode-classic-sidebar` reproduces the classic (pre-redesign) OpenCode
sidebar layout inside the DSH Web UI. It ships two halves:

- `client.js` — a static Client module. It registers three slots:
  `sidebar.workspaces` (the project column and session list),
  `sidebar.footer.action` (the balance chip and the OpenCode Go usage chip) and,
  on Windows only, `shell.overlay` (the panel buttons in the caption strip).
- `index.js` — a Host plugin that serves the balance, OpenCode Go usage and
  session rename routes over `connection.fetch`.

```yaml
- insert:
    - id: opencode-classic-sidebar
      name: dsh-opencode-classic-sidebar
```

"Classic" is the layout only: the project column, the session list beside it and
the panel buttons in the window strip. No OpenCode code is used, and this bundle
is not affiliated with the OpenCode project.

![The sidebar with the project column, the project header, the New session bar and the session list](../assets/sidebar-overview.png)

The screenshot shows the current arrangement: no brand row, the **New session** bar
between the project header and the session list, and no duplicate **+** in the
header. The caption strip with the panel buttons is above the cropped area.

## How the region is taken over

The shipped `WorkspaceBrowser` occupies the single `sidebar.workspaces` slot at
priority 0. SlotCore sorts a cell's entries by priority ascending and the outlet
renders the first one, so this bundle registers at priority -1 and becomes the
active occupant. Data comes from the slot's own standard props
(`useWorkspaces`, `useSessions`, `useSessionStatus`, `useSessionRetainInfo`),
and every mutation goes through public Client services:

- `uiWorkspace.openSession`, `startSession`, `forkSession`, `pinSession`,
  `unpinSession`, `archiveSession`, `unarchiveSession`, `pickDirectory`;
- `workspaces.create`, `rename`, `delete`;
- `layout.selectPanel` for the panel buttons.

The one exception is session rename: there is no Client service for it, because
the shipped dialog lives inside the replaced browser. The Host half exposes
`POST /api/dsh-opencode-classic-sidebar/session-rename` with
`{ sessionId, title }` and calls `ctx.get('sessionController').rename(...)`. A
missing service answers 503 and the Client shows a failure notice.

## What the sidebar carries

- **Project column** — tiles with initials, a tooltip and a stable per-project
  hue (`TILE_TONES` palette, hashed from `workspaceId`; light values on `:root`,
  dark values on `body[data-ds-dark-theme]`). The first tile is neutral **All**
  (every non-archived session), the last one is the **+** add-project tile.
  Clicking a tile opens the newest session of that project.
- **Session list** — rows with title and relative time. The **…** button appears
  on hover in place of the time, and right click opens the same menu: pin/unpin,
  mark/unmark, rename, fork, copy id, archive; archived rows get restore instead.
  Pinned sessions sort first, in Host order. A mark is a local bookmark kept by
  the Host half under DSH_HOME (`dsh-opencode-classic-sidebar/marked.json`): it
  changes no Session state, does not reorder rows, and only bolds the row title
  (`data-marked`).
- **Subagent tree** — only the lineage of the open Session is drawn. When the
  main view holds a subagent, each ancestor gets exactly one nested child row
  (`origin === 'subagent'`, walked up the `parentId` chain, at most four levels
  deep); siblings and unrelated children stay hidden, and the archive view has
  no tree. A child row opens through its durable `SubagentAddress`
  (`{ parentSessionId, childSessionId, mode }`), with the mode read from the
  parent's `subagentCatalog` projection and `unknown` as fallback, so the
  shipped breadcrumb and read-only composer work.
- **Markers** — `retainedBy.mainView > 0` rings the tile of the project holding
  the open session; running sessions spin a ring, sessions waiting for an
  answer pulse red faster, `completionUnread` shows a green dot. One marker per
  tile by priority attention → running → unread. The **All** tile carries none of them: it
  filters every project at once, so a dot on it would point at no project; its
  tooltip still lists the summed hints. `prefers-reduced-motion` is honoured.
  A running subagent keeps its ancestors spinning even while their own Agent is
  idle between turns.
- **Project header** — project title, session count, the project **…** menu, the
  archive toggle and the shortened `~` path of the workspace (full path in the
  tooltip). Starting a chat lives in the New-session bar below, so the header
  carries no duplicate **+**.
- **New session** — a full-width button between the project header and the
  session list. The shipped bar above the column is hidden while the pane
  renders, so the action sits next to the project it starts in; in the collapsed
  rail the pane is absent and the shipped control stays.
- **Two shipped rows removed** — the brand (mark + wordmark) is gone and the
  Windows logo band collapses to zero height, so the column starts right under
  the caption strip. The collapse toggle survives: on Windows it is
  `position: fixed` over the caption strip, the same trick the shipped collapsed
  state uses.
- **Archive view** — archived sessions of every project, with restore.
- **Balance chip** — reads `/api/dsh-opencode-classic-sidebar/balance` (GET) and
  `/balance/refresh` (POST), caches a reading for 30 s, polls every 60 s and on
  window focus, and keeps the day's spend baseline under
  `DSH_HOME/dsh-opencode-classic-sidebar/day-spend.json` (falling back to the
  earlier `dsh-projects-rail` and `dsh-rail` files once, so an existing history
  survives).
- **OpenCode Go usage chip** — reads `/api/dsh-opencode-classic-sidebar/opencode-go/usage`
  (GET) and `/opencode-go/usage/refresh` (POST). The Host calls
  `https://opencode.ai/inference/go/v1/usage` with the `OPENCODE_GO_API_KEY`
  credential (environment first, then the credential store) and returns the
  `rolling` (5 hours), `weekly` and `monthly` meters: `status`, `percent` and
  `resetsAt`. Go is a subscription, so these are percentages of its limits, not
  money. The chip shows the monthly percent as its main reading and the 5-hour
  and weekly percents beside it; the tooltip lists all three with reset times;
  click opens the Go console, Shift+click refreshes. It hides itself when the
  key is not configured. The 30 s cache is separate from the balance one, and
  the client polls it every 60 s and on window focus.
- **Panel buttons (Windows only)** — the Plugins and Schedules buttons render in
  the caption strip next to `[data-windows-menu]`, and the shipped navigation
  list is hidden by a rule scoped to `html[data-windows-titlebar]`, so other
  platforms keep it.

## Styling notes

The bundle inherits theme tokens (`--dsw-alias-*`, `--dsw-specific-sidebar-fill`)
and ships one `<style>` element per plugin effect. The shipped sidebar chrome is
replaced through the seams the shell keeps stable, never through CSS-module hashes:

- `[data-slot="sidebar.brand.mark"]`, `[data-slot="sidebar.brand.name"]` — the
  brand slots, whose contents are hidden;
- `data-window-drag` on the logo row plus `:has()` — hides the wrapper that held
  the brand (on Windows that wrapper is also a New Session button) and, under
  `html[data-windows-titlebar]`, collapses the row's 40px band;
- `data-platform` on the document element keeps the macOS rail's mark slot (the
  toggle reuses it) untouched;
- `:has(.dpr-pane) > :has(> [data-slot="sidebar.session.action"])` — hides the
  shipped New-session row exactly while this pane renders, so the collapsed rail
  keeps its control.

A sidebar redesign can drop these decorative rules; it cannot break the list
itself, which uses its own classes.

## Limits

- Search, drag ordering and multi-select are not implemented; **All** covers the
  reachability the shipped search provided.
- Sessions cannot be deleted: the harness API exposes archive/unarchive only.
- The rename route depends on an internal Host service (`sessionController`);
  a future release can move or rename it, and the action then reports failure.
- `engines.dsh` is `>=0.2.2-rc.1 <0.4.0-0`; the 0.3.0-rc.3 client slots, props,
  host routes and sidebar DOM were re-checked before widening the range.

## Verification

`node harness.cjs` builds the module in Node with a fake React hook engine, fake
host globals, fake Client services and fixture workspaces/sessions, then asserts
the flows above (project creation through the picker, session and project menus,
the archive view, the rename request body, the injected stylesheet and the
caption-strip buttons). It prints `harness OK` plus a JSON summary.
