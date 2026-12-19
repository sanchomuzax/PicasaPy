# Responsiveness plan: what has to change for realistic library sizes

Status: proposal, based on measurements from one machine and one library (see
"How this was measured"). It is meant to be corrected by the maintainers, not
taken as a verdict.

## Summary

Release 1.0.185 stays usable on small libraries, but on a library of roughly
88,000 files in 24,000 folders the first scan made the window report "not
responding" for long stretches, froze for tens of seconds at a time, and used
up to 2.8 GB of RAM. Every cause found so far was a concrete defect in how work
is organised, not a property of Python itself:

- a pairwise comparison that is quadratic in the number of changed folders,
- filesystem calls and database reads on the UI thread,
- a sidebar that creates one widget per folder,
- full reloads where an incremental update would do.

These are fixable. They are also the kind of defect that a test suite built
from small fixtures cannot find, and the project has no scale benchmark that
would. The only published one (ADR-001) is a 5,000-thumbnail grid demo. The
same ADR mentions libraries of 140,000 photos as the size to be taken seriously.

Whether the Python core can meet the targets below once these defects are fixed
is **not yet known**. The plan therefore ends with a decision point backed by
measurements, instead of an assumption in either direction.

## Measured findings

All numbers: Windows 11, 4 cores, release 1.0.185 built from source with
PyInstaller, a library of about 88,000 files in 24,000 folders (mostly a
Lightroom "Smart Previews" cache plus ordinary photos), first scan, `py-spy`
sampling at 50 Hz.

| # | Finding | Evidence | Status |
|---|---|---|---|
| 1 | `_coalesce_watcher_changes` compared every changed folder with every other one and rebuilt both `Path` objects on each comparison: O(N²). One background thread held the GIL at 100% of a core for 1,600+ CPU-seconds while the UI thread idled; the window was "not responding". | `py-spy dump`: thread `picasapy-sync-dirty` active+gil in `_coalesce_watcher_changes`. A benchmark of the old code had not finished after 200 CPU-seconds on batches of 1,000 to 4,000 folders; the new code handles 20,000 folder events plus 5,000 file events in about 1.2 s. | Fix proposed in a separate PR |
| 2 | Scan-progress handler refreshed the whole grid on the UI thread, throttled by a fixed 1.5 s measured from the *start* of the previous refresh. A refresh longer than 1.5 s was followed immediately by the next one, so the UI thread never got a free slice. | `py-spy dump`: UI thread in `_on_sync_progress` → `_refresh_view` → `all_photos`, sort, `.picasa.ini` reads. | Fix proposed (adaptive back-off) |
| 3 | `_root_for_folder` resolved the event's folder and every watched root with `Path.resolve()` (an `lstat` per path component) on the UI thread, for every progress event. | 22 of 75 s of UI-thread time in `path_key` → `Path.resolve`. | Fix proposed (short-lived key cache) |
| 4 | The sidebar folder list lays out all its rows (`Layout.preferredHeight: count * rowHeight` in `FolderPaneContent.qml`, with the outer pane scrolling), so QML instantiates a delegate for every folder. 24,000 folders → one model reset costs 13.6 s on the UI thread. | `py-spy record`: `FolderListModel._set_rows` → `endResetModel` 13.6 s of 38.6 s UI-thread time; RSS 2.8 GB, 920 MB after the cache folders were excluded. | **Not fixed** |
| 5 | The default exclusion list was the 2000s-era Picasa list. "Scan the whole computer" (first-run option) walked `ProgramData`, `$Recycle.Bin`, `System Volume Information` and `*.lrdata` caches. | Index contents; first launch froze. | Fix proposed (names added) |
| 6 | Closing the window did not finish within 60 s during a scan, so the process had to be killed. | Observed once; cause not profiled. | **Not investigated** |
| 7 | At launch the app crashed (`Qt6Core.dll`, `0xc0000409`) on a database with `malformed database schema (folder_scan_state) - invalid rootpage`. The app logs the error and then fails instead of recovering. The bundled SQLite is 3.50.4, and the app itself warns that versions before 3.51.3 can corrupt a database under parallel WAL writes. Cause of this corruption unknown. | `errorlog.txt`, Windows Application event log. | **Not fixed** |

## What should change

Ordered by how much responsiveness each item buys per unit of work.

### A. Make the UI thread do no I/O and no O(N) work (highest value)

1. **Rule:** the UI thread may not touch the filesystem, may not query more
   than the visible window from SQLite, and may not do work proportional to
   the library size. Today it still does all three: `Path.resolve`/`stat`
   (findings 2, 3), per-folder `.picasa.ini` reads in the grid ordering path,
   and `network_ini_document` → Windows drive-type queries.
2. **Enforce it, do not just remember it.** The project already has a main
   thread watchdog (`picasapy.perf.foszal_figyelo`) that logs when the UI
   thread is busy. Turn it into a test gate: run the scale benchmark (E) and
   fail if any single UI-thread stall exceeds a budget (suggested: 100 ms
   interactive, 250 ms during a scan).
3. **Move the refresh pipeline off the UI thread.** Compute the next grid
   state (query, sort, ini ordering) in a worker; hand the UI a ready snapshot
   or, better, a diff.

### B. Virtualise and update incrementally

1. **Virtualise the folder sidebar** (finding 4) and the hierarchy view
   (`FolderHierarchyView.qml` uses the same `rowCount * rowHeight` pattern). A
   `ListView` sized to the pane and scrolled by the outer `Flickable` offset is
   the usual pattern. The delegate count must be bounded by the window height,
   not the library size.
2. **Stop resetting models.** `FolderListModel._set_rows` does
   `beginResetModel`/`endResetModel` whenever the rows differ. Use
   `beginInsertRows`/`removeRows`/`dataChanged` with a prefix/suffix diff, so a
   scan that adds folders does not rebuild the list and lose scroll state.
3. **Cap event rates.** Progress signals are queued to the UI thread without
   back-pressure. Coalesce them (latest value wins) at the producer.

### C. Scan pipeline

1. Batch database commits; measure the per-folder round trips through
   `_GuardedConnection` (it showed up as the dominant cost of the scan thread
   once the UI was fixed).
2. Make CPU-bound parts (EXIF/metadata, hashing, face detection) not depend on
   the GIL: worker processes, or native code that releases it. Face detection
   already does this partly (OpenCV).
3. Skip derived and cache trees by default (finding 5) and say so in the first
   run dialog. The "whole computer" choice should warn about cost and show an
   estimate.

### D. Reliability of the index

1. Run `PRAGMA quick_check` (or catch `DatabaseError`) on open; on failure,
   move the file aside, rebuild from the folders and `.picasa.ini` files, and
   tell the user. A malformed index must not crash the app.
2. Ship SQLite 3.51.3 or newer (the app already prints the warning, finding 7).
3. Make shutdown cooperative and bounded (finding 6): workers observe a
   cancellation flag, the window closes in seconds, and the process is never
   killed mid-write.

### E. Measure at the scale you claim

1. A synthetic-library generator: 100,000 photos in 20,000 folders (small
   files are enough; scan cost is dominated by folder and file counts).
2. A scripted run recording: UI-thread stall histogram (from the watchdog),
   peak RSS, time to first grid, time to scan complete, time to quit.
3. Budgets in CI (non-blocking at first, blocking once stable). Suggested
   starting point, to be revised by the maintainers: no UI stall over 250 ms
   during a scan, peak RSS under 1 GB at 100,000 photos, quit under 5 s.
4. State the target library size in the README. Without a target, "fast
   enough" cannot be tested.

## Decision point: is a Python core enough?

Do A to D first, then run E. Then decide with data:

- If the budgets are met with the scan and indexing in Python worker
  processes, the stack is fine and the remaining work is ordinary tuning.
- If they are not met because of interpreter overhead (pure-Python loops over
  millions of rows, serialisation between processes, GIL contention that
  cannot be moved to worker processes), move the hot core (scanner, indexer,
  thumbnailer) to a native component with a narrow interface, and keep Python
  and QML for the UI and orchestration.

This is a question the maintainers are best placed to answer. The point of this
document is that the answer should come from the benchmark in E, and that
until then the README should not imply that large libraries are supported.

## How this was measured

- Thread CPU sampling: `Get-Process` thread `TotalProcessorTime` deltas over 5 s.
- Stacks: `py-spy dump --pid <pid>` and
  `py-spy record --pid <pid> --duration 75 --rate 50 --threads --format raw`.
  `py-spy` finds the interpreter in a PyInstaller build.
- Responsiveness: `Process.Responding` polled once per second for 75 s
  (before the fixes: 26 of 75 samples "not responding", longest stretch 26 s;
  after: 0 of 75).
- Limits: one machine, one library, one operating system, release 1.0.185.
  Linux and macOS behaviour, and other library shapes, were not measured.
