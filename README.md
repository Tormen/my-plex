# my-plex

Still under heavy development, but already somewhat usable.

The swiss-army knife for PLEX - a comprehensive Plex media management tool with direct database access and PLEX API access, intelligent caching for offline usage.

**25,000+ lines of Python** | **750+ tests** | **Offline-capable** | **60x faster than Plex API**

## Features

### Library & Media Management
- **List libraries** (`--list`, `--libraries`) with supported/unsupported status
- **List media** across all libraries with flexible filtering (by type, language, watch status, labels)
- **Filter tokens** — intuitive shorthand: `watched:no rating>7 genre` (bare field names add display columns without filtering). `field!=value` lists every item `field:value` leaves out, one without a value included (a number field: only the items that have the number); `<` `<=` `>` `>=` compare numbers only and are refused on a text field such as `codec`
- **Title search** — bare words search movies/series by title AND filepath: `my-plex tagesschau` (episode title search with `ep:word`). Free text is normalized via `CLI_TEXT_NORMALIZE_REGEX` (default: collapse non-alphanumerics to spaces) on both sides, so `emily.in.paris` matches "Emily in Paris" and `who's-that-girl` matches "Who's That Girl". When the search resolves to a single Series (every hit traces to one series, no stray rows), my-plex renders the multi-line detail view — identical to `my-plex Series:NNN`. Use `-V` to keep the table view. A bare word beside `--info` or `--run-tests`, which exit before any list filter is read, is refused by name (err 00253) instead of being ignored.
- **Column hiding** — `-field` removes columns: `my-plex lib1 -file` hides FILEPATH
- **A filter hides its own column** — `genre:comedy`, `rating>7` (any filter token) filter and hide the column they filter on, whose every cell would repeat the filter; `FILTER_HIDES_COLUMN = False` in `~/.my-plex.conf` shows it instead. `+field:value` always filters AND shows the column (`my-plex lib1 +genre:comedy`), `-field:value` always filters AND hides it, and a bare field (`genre`) still adds the column. DEFAULT_SCOPE's tokens hide nothing
- **Sort** — `sort:<field>` orders the listing by that field and shows its column: `my-plex type:movie genre:romance genre:comedy unwatched sort:rating` lists by RATING, highest first. A number sorts highest first, text A-Z; `sort:<field>+` sorts lowest first (A-Z) and `sort:<field>-` highest first (Z-A). Rows without the value come last. Without `sort:`, a filter sets the order (`bitrate>` highest bitrate, `unwatched` highest rating, `year>` newest); with no filter, rows are ordered by filepath. `my-plex --help scope` lists the sortable fields.
- **External ID URLs** — bare `imdb` / `tmdb` / `tvdb` tokens add a clickable URL column to each row (episodes inherit IDs from their parent series)
- **Per-library audio-language stats** — `--update-cache` builds a per-library `{lang: [keys]}` index, surfaced as a `LANGUAGES` column in `--list-libraries` (e.g. `en* 79%, fr 15%, de 2% [MULTI]`). Mark a library multi-language by adding `('lib', 'MULTI')` to `AUTO_RESOLVE_AUDIO_LANGUAGE_BY_LIBRARY` — `--list` then auto-shows the AUDIO column for results from that library, and `--no-audio-language --resolve` always prompts (no autoresolve)
- **Movies-only result layout** — when a `--list` result set is all movies, my-plex auto-replaces FILEPATH with YEAR + TITLE + ORIGINAL-TITLE columns. Use bare `path` / `filepath` / `file` token to bring FILEPATH back
- **End-of-filters marker** — `--` makes every following token a literal title search, bypassing filter heuristics: `my-plex -- imdb` searches for the word "imdb" in titles
- **DEFAULT_SCOPE** — config variable for default filters applied to all listings (e.g. `watched:no`)
- **Smart rollup** — episodes with identical display values collapse into Season/Series rows, with matched/total counts when filters are active
- **Supported libraries** — Personal Media libraries (agent=none) are automatically excluded from all operations
- **Duplicate detection** with intelligent classification (exact duplicates vs re-encodes vs true multi-version)
- **Problem scanner** (`--problems`) — driven by the `PROBLEM_CATEGORIES_REGISTRY` single source of truth (v2.69+). Runs every registered category in one pass; counts cached after every `--update-cache`. Use `my-plex --help problems` for the auto-generated category list, or `my-plex --print-problem-categories-md` to regenerate the table below.
  - **Current categories** (auto-generated — regenerate by running `my-plex --print-problem-categories-md`):

    | # | Category | CLI flag | TSV-only? | Description | Fix |
    |---|----------|----------|-----------|-------------|-----|
    | 1 | `broken` | `--broken` |  | Broken/truncated media files (probe error, low bitrate, file not found) | `my-plex --broken --resolve` |
    | 2 | `excess_versions` | `--excess-versions` |  | Entries with 3+ file versions (likely accidental duplicate imports) | `my-plex --excess-versions 3` |
    | 3 | `tsv` | — | ✓ | Episode-scrape failures: no external IDs, misidentified series, truncated titles | Inspect `episodes.err`; re-run with corrected source |
    | 4 | `unmatched` | `--unmatched` |  | Items not matched by Plex metadata agent (`local://` guid; needs Fix Match) | `my-plex --unmatched --resolve [--auto]` |
    | 5 | `no_audio_language` | `--no-audio-language` |  | Items whose audio tracks have no language tag set in Plex | `my-plex --no-audio-language --resolve` |
    | 6 | `unsorted` | `--unsorted` |  | Series with episodes directly in series dir (no season subdirectories) | `my-plex --unsorted --fix` |
    | 7 | `mismatched` | `--mismatched` |  | Title-vs-directory mismatches + multi-version Plex grouping mismatches | `my-plex --mismatched --resolve [--auto]` |
    | 8 | `junk` | `--junk` |  | Sample / RARBG promo / tiny-placeholder files bundled with healthy media | `my-plex --junk --resolve` |
    | 9 | `multi_movie_folder` | `--multi-movie-folder` |  | Wrappers hosting ≥2 distinct Plex Movies (Plex expects 1 Movie per folder) | Split into per-movie wrappers (manual or `my-plex --mv-to`) |
    | 10 | `library_language_mismatch` | `--library-language-mismatch` |  | Items whose audio language disagrees with their library's configured language | Move to the correct language library (manual or `my-plex --mv-to`) |
    | 11 | `bad_structure` | `--bad-structure` |  | Media files nested too deeply (Movie >1 dir below lib root, Episode >2) | `my-plex --bad-structure --resolve` |
    | 12 | `misplaced` | `--misplaced` (alias: `--wrong-library`) |  | Items whose content type does not fit their library (Series-of-Movies, Movie-with-SxxEyy) | `my-plex --misplaced --resolve` |
    | 13 | `numbering_issues` | `--episode-numbering-issues` | ✓ | Plex vs scraped numbering disagreement (e.g. Plex E101 vs scraped E01) | `my-plex --renumber --plex` |
    | 14 | `reencode` | `--reencode` |  | Media files whose codecs cannot stream-copy (requires re-encoding) | `my-plex --reencode` |
    | 15 | `remux` | `--remux` |  | Media files whose container is outdated but streams can be copied unchanged | `my-plex --remux` |
    | 16 | `missing_episodes` | `--missing` |  | Episodes present in scraped data but missing from Plex / disk | `my-plex --missing <SERIES>` |
    | 17 | `renumber` | `--renumber` | ✓ | Episodes whose filename has no S0xE0x, or not the one scraped data has for its day (renaming fixes) | `my-plex --renumber --fix` |
    | 18 | `renumber_nodata` | — | ✓ | Episodes without scraped data — can't verify numbering | `my-plex --renumber -V` |
    | 19 | `renumber_season` | — | ✓ | S-number in filename doesn't match the parent season directory | `my-plex --renumber -V` |
    | 20 | `renumber_abs` | — | ✓ | Plex's episode ordering disagrees with scraped data | `my-plex --renumber -V` |
    | 21 | `unrecognized` | `--unrecognized` |  | Top-level entries in Plex DB that the cache cannot resolve | `my-plex --unrecognized` |

  - **Disabling categories** — add unwanted names to `PROBLEM_CATEGORIES_DISABLED` in `~/.my-plex.conf`, e.g.
    ```python
    PROBLEM_CATEGORIES_DISABLED = ['remux', 'junk']
    ```
  - **Interactive resolve flows** — every `--resolve` writes a JSON log to `~/.my-plex/logs/<cmd>_<TS>.json` (mode 0600; a second one in the same second is `<cmd>_<TS>_2.json`), complete or not at all, never over an earlier one. Notable:
    - **`--mismatched --resolve [--auto] [--try]`** (v2.68) — for each title-vs-directory mismatched Series, queries Plex's own metadata agent. Picker keys: `1-N` pick, `t` another title for the Plex agent, `T` another title for the online engines, `i` an external ID to force-match (`tvdb:NNNNN`, `tmdb:NNNNN` or `imdb:ttNNNNN`). In `--auto`, falls through Plex agent → TMDB/TVDB/fernsehserien.de online lookup → synthesizes a `searchResult` from the candidate's external ID → `series.fixMatch()` — without operator intervention when conf ≥ `UNMATCHED_RESOLVE_AUTO_CONFIDENCE_PCT` (default 90%). First, a series that holds **two shows** is split: Plex can take a new show's folder into a series with a similar name, so that one episode holds a file of each. They count as two shows when no such pair has about the same length (the longer is at least 1.5 times the shorter). The folder with the most episodes keeps Plex's match; the other becomes a series without a match, titled after its folder, the title locked so that a refresh keeps the two apart. Such a series needs no list of episodes from the web: it gets no `episodes.err`, `--unmatched` leaves it out, and `--sort-new` numbers a new recording after its last one. Watched marks, ratings, labels, collections and playlists are given back to each episode; `--try` only shows the split.
    - **`--unmatched --resolve [--auto] [--try]`** — renames wrappers to canonical title + year, then re-triggers Plex's matcher.
    - **`--bad-structure --resolve [--auto]`** — flattens nested wrappers; a bare movie at the library root gets a folder of its own, with its sidecars by the same rule as `--sort-new`'s. A conflict asks one key: `[f]latten anyway / [s]kip / [v]iew / [q]uit` (the flattens done stay). An item whose on-disk check failed (ssh, find) is NOT CHECKED: skipped, with a WARNING naming the rc.
    - After these renames and flattens, after `--sort-new`'s movie routes (`SORT_NEW_MOVIE_ROUTES`), and after `--naming --resolve` / `--revert`, `--rename` and `--renumber --fix` when each file keeps its item in Plex, and after the renames of `--reencode --mark`, Plex scans each folder a move changed, that folder alone (`section.update(path=)`, printed `> Plex scans <folder> in '<library>'`) -- also when its "Scan my library automatically" is on, whose disk events may never come.
    - **`--misplaced --resolve`** *(v2.69, in progress)* — disk-level transition between media types (Series-of-Movies → Movie library; Movie-with-SxxEyy → Series library). A file whose new name is taken is reported as `move failed`: it stays, nothing of its folder goes to the trash, and its Plex entry is kept. After the move of a Series-of-Movies the sidecars left in the series' own folder go to the trash; a folder with a video that was not moved stays as it is, and the summary names that video.
- **Changed metadata and replaced files** — a plain `--update-cache` takes titles, years, summaries and matches changed in Plex while the file stays the same (keeping its ffmpeg metadata), and takes a file replaced under its old name once Plex has scanned it: the new size, codecs and duration, and its ffmpeg metadata is collected again
- **Managed-orphan cleanup during `--update-cache`** (v3) — every `--update-cache` run prunes the sidecar files it owns:
  - `disk_map.json` entries whose filepath no longer exists are removed.
  - `episodes.err` files in series directories that have vanished are trashed (`move_to_trash`, recoverable via Finder).
  - Summary block (`>>> --update-cache: managed-orphan housekeeping`) only printed when something was pruned. Use `-V` to see the full filepath list.
  - Files outside `--update-cache`'s ownership (state-preservation sidecars, raw sidecar files in library roots, empty directories) are NOT touched here — those are `--orphaned`'s job.
- **Orphan detection** (`--orphaned`, v3) — housekeeping pass over library roots + the my-plex state directory. Three independent sub-categories; default = all three:
  - `--orphaned --files` — sidecar files (`.nfo`, `.srt`, `.jpg`, `.png`, …) whose video sibling has vanished. 2-character language suffixes are stripped from the candidate stem when matching (`movie.de.srt` is owned by `movie.mkv`). Cover-art files (`cover.jpg`, `folder.jpg`, `poster.jpg`, `fanart.jpg`, `banner.jpg`) are kept while any video lives in the same directory. A series' own episode-list files (`episodes.tsv`, `episodes.tsv.*`, `episodes.err`) are kept while any video lives in or under that folder.
  - `--orphaned --dirs` — empty directories anywhere under the library roots (BSD-compatible `find -mindepth 1 -type d -empty`). `--resolve` rmdirs them.
  - `--orphaned --my-plex` — stale `~/.my-plex/state-preservation/<rk>-*.json` sidecars whose cache key no longer exists in `OBJ_BY_ID`.
  - `--orphaned --resolve [--try] [--yes]` trashes files (`move_to_trash`) and rmdirs empty dirs, looping until idle so a dir emptied by sidecar trashing is caught in the next pass. JSON log at `~/.my-plex/logs/orphaned_<TS>.json`.
  - `--cleanup` runs `--junk --resolve`, then `--orphaned --resolve`. A pipeline (`PIPELINES`) hands its `--try` to every phase that has a preview and does not run one that has none; its `--yes` goes to every phase. See `my-plex --help pipelines`.
  - Scope-aware: `my-plex MOVIE_LIB --orphaned` narrows the walk to one library. See `my-plex --help orphaned`.
- **Canonical naming** (`--naming`, v3) — template-driven renames from the `NAMING_RULES` CONF dict (opt-in; empty by default):
  - Per object type (`MOVIE_FILE` / `MOVIE_DIR` / `EPISODE_FILE` / `SEASON_DIR` / `SERIES_DIR`) a rule defines a `template` of cache-field variables — `'{{TITLE.lower.nodiacritic.dots}} [{{YEAR}}]'` — plus optional sed-style `transforms` (regex/replacement pairs with backrefs).
  - Modifiers chain with dots, applied left-to-right: `.lower` `.upper` `.dots` `.nodiacritic` `.nopunct` `.alnum` `.pad2`/`.pad3`.
  - Canonical name shape: `<templated base> [user label …] [DPM marker …]<.ext>` — user `[label]` tokens and sidecar-owned DPM markers are preserved (configurable via `preserve_labels` / `preserve_markers` / `preserve_ext`).
  - `--naming [SCOPE]` previews (read-only, KEY-first table); `--naming --resolve [--try] [--yes]` applies — conflicts abort before any rename, sibling files (`.nfo`, `.srt`, …) follow automatically (as at every rename: a file whose folder cannot be listed keeps its name and counts as failed), and the cache is updated in-process. JSON log at `~/.my-plex/logs/naming_<TS>.json`.
  - `--naming --rename-list FILE` takes the names from a tab-separated file (columns `old`, `new`, `why`) instead of `NAMING_RULES`: a file may also get another episode number or go to another folder of its library. The preview lists every row, also those left alone (empty `new`) with their `why`. As with every `--naming --resolve` and `--revert`, a rename that failed is named, the others are done, and the run ends with exit status 1.
  - An episode whose folder or number changes becomes a new item in Plex: its watched state, resume position, rating, labels and playlists are kept in `~/.my-plex/state-preservation` and given to the new item after a scan of the whole library, to each episode of a double file; a stopped run is finished by the next `--resolve` or `--revert`. Plex's scan moves what was watched from the episode a file leaves to the one it goes to, so along a row of renumbered files to the last: each file gets its own state back, "not watched" too, and so does a file that stays where another one joins or leaves it; files that become one episode get the state of the most watched. An episode watched after the rename and before the scan keeps that. `--rename` and `--renumber --fix` rename the same way.
  - Every applied rename records the FIRST original name as `naming_original` in `disk_map.json`; `--naming --revert [SCOPE]` restores it even across multiple `--naming` runs.
  - Items whose template references an empty/missing field are skipped (listed with `-V`), never crashed. See `my-plex --help naming`.
- **On-disk file labels** — `[label]` markers embedded in filenames/directories, read during `--update-cache`, indexed for instant offline lookup
- **Interactive resolution** — guided duplicate/language cleanup, one key per choice: `[s]kip`, `[u]ndo`, `[A]` apply the pending choices and continue, `[q]uit` applying them, `[Q]` cancel discarding them (asks first when any are pending). In every `--resolve` wizard (and `--disk2plex`, `--mv-to`, `--sort-new`, `--naming --revert`), Ctrl-C exits 130 and input that ends before an answer is an ERROR (exit 1): what is pending is not applied, what was already done stays, is saved to the cache and is logged (a Ctrl-C while an item is being written first finishes that item; a second Ctrl-C stops at once, unsaved), and a script piping answers in never reads the stop as a finished run
- **Your own words at any question** — at a terminal every question offers `[w]` (write a note, then the question is asked again) and `[b]` (send it back with your words: nothing is done for that item); where a line is typed, `Ctrl+W` and `Esc` are the same two. E.g. at `--unmatched --resolve`, `b` and "the folder holds two films" skips that film. The words are kept in `~/.my-plex/notes`, one file each with the question above them; my-plex only writes there.

### Episode Management
- **Missing episode detection** (`--missing`) — compares what you have vs what should exist: counts the aired episodes not on disk, a wholly missing season on one line; episodes without an air date are listed apart
- **Episode list coverage** (`--coverage`) — the other way round: how many files of each series, and of the whole scope, its `episodes.tsv` has by day, one day off, by number only, by title only or not at all; `-V` names the files not in it. Shows whether an episode source can be trusted for a library
- **Which episode a broadcast is** (`--get-episode-infos SERIES`) — one rule, for `--sort-new` and for other programs: the episode list's own number for that day, else the one after the last. It reads requests on standard input and writes nothing (`my-plex --help get-episode-infos`)
- **Multi-source episode data** with automatic fallback chain:
  - **TVDB** (API, most complete for TV, free key)
  - **TMDB** (API, good fallback, free key)
  - **fernsehserien.de** (web scraping, German TV, no key needed) -- a saved `# slug:` wins over search;
    otherwise searched by Plex's title, then by its original title, including delimited prefix/subtitle
    parts (`Prefix - Show`, `Show: Subtitle`). A page of neither, or of another year, is refused, and a
    list that came from one is replaced, its file kept beside. When two pages share a title across years
    (remake vs original) and the folder's files fit the other year strictly better, that page is taken
    with a warning (`# year_from_files: YYYY`). Documentary guides whose films carry no episode number
    keep every film by day and title (`season=0`, `episode=0`) across all own `/0/<id>` guides; a
    seasonless list (`season=0` only) matches a single-season `S01` library as well as `S00`. A page
    without episodes never writes an empty `episodes.tsv`, and a run always names why a series has no list
  - An episode's day is its first on TV, the day a recording names; a streaming service's, often some
    days before it, stands only where fernsehserien.de names no other
  - A show's Specials are season 0 of its list, read again each time. TVDB's are left out, as are
    those of a show without seasons on fernsehserien.de, whose own episodes are season 0. `--rename`
    and `--renumber` go by the seasons alone: no `S00` file gets another name because of them
  - When a list is read again, what the source says of an episode now stands, its title and its day; what it does
    not say stays
  - Where fernsehserien.de has a second episode under a number, marked with a letter (32, 32a, 34), that one stands
    at the number left out, 33, and so does its file (`S16E33`). Where no number is left out, and where the site gives
    an episode none, it is not in the list, and the run names it with its day
  - One list holds one source: when the source changes, the list starts anew, and its file is kept beside
    as `episodes.tsv.<date>`
  - A refresh replaces the list in one rename, and the new one keeps the old one's mode and ACL; a further
    list of the same date is kept as `episodes.tsv.<date>.2`, `.3`, ...
  - Automatic fallback: if primary source returns 0 episodes, tries next source
  - A source that does not answer a request leaves the list as it was, with a warning: it is never replaced
    by half a list, nor by another source's
- **Auto-detection** of episode source from library agent + language
- **Sort new recordings** (`--sort`; legacy synonym `--sort-new`; or `--unsorted --fix`) — organizes unsorted recordings across **all libraries** (series-type AND movie-type)
  - **`--sort --redo` / `--sort-new --redo` (v2.67+)** — strip the `SxxEyy` marker (regex configurable via `SORT_NEW_SXXEYY_REGEX`) from each filename in scope whose day a complete episode list has under another number, and sort it afresh. Any other number stays: nothing else says which broadcast the file is. A file whose name another one has in the series root stays where it is and is named; an empty `touch` placeholder is replaced. Use after a `--mismatched --resolve` re-binds a series to a new metadata source.
  - **Season-token wrapper consolidation (v3)** — phase 0 of every `--sort-new` run. Release wrappers whose directory name carries a season token (`<series>.s01.<release junk>`, regex configurable via `SORT_NEW_SEASON_TOKEN_REGEX`) are consolidated into `<library_root>/<series>/s<NN>/`: the wrapper name is cut at the token (part before = canonical series name, digits = season). Flat wrappers (episodes at depth 1) and layered ones (already holding an `s<NN>/` subdir — layer stripped) are both handled; several wrappers of one series merge into one series dir. A move never replaces a file, stale fake-series artifacts (`episodes.tsv*`, `episodes.err`) are trashed, the emptied wrapper is `rmdir`'d, and cache + `disk_map.json` update in-process with JSON log written. A real series whose title merely contains `.sNN` is left alone (layout guard).
  - Series libraries: a file's episode is the one in its name (`S01E02`, a range `S01E02-E03`), else the one the episode list (`episodes.tsv`) has for the day in its name (`15.01.19_20-15_`, else `2015-01-19`, else `19. Januar 2015`; never the day in a `[vu@2023-04-03]` mark), else -- when the list is complete and one finished season goes on past it, or when no source has a list of the series, all it has is in season 1 and the file is more than a day later than every one there (a show of one broadcast a year) -- the one after the last (`[next]`). It is never guessed: a day with two episodes, a day after a listed one (it may be a repeat), a day another file already has and a repeat or special recorded more than 90 minutes from its day's own broadcast are `[skip]`, with the reason; the number put in the file's name settles it. In a folder for new recordings (`s0x`, `,new`) a name may begin with its episode: `S18E41 - …` and `S18E46-E47 - …` go to their season as they are, unless a file of another day has that number; in `SxxExx - …` the list's number for its date, else the one after the last, is put in for `SxxExx` (`S01E01`, `S01E02`, … in a series no source has a list of). One that cannot be placed stays and is named in an ERROR line, exit status 1. An episode list with a cut line gives no number. A cached `<24h` list is fetched again, once per series, when it lacks the day of an unsorted file; `--force-tsv` always does
  - Movie libraries: creates a directory for each bare video file; `SORT_NEW_MOVIE_ROUTES` then moves a movie's own folder whole to its library, and from a folder it shares with another item only its file and sidecars, into a new folder of its own. One whose place there is taken is not moved, and an error names the place; with `--force` what is there (the folder of that name whole, or the one file with its sidecars) goes to the trash first, unless another movie is in it
  - A video's sidecars (`.srt`, `.nfo`, …) go with it, `X.srt` beside `X [marker].mkv` included; another video (`Film.cut.mkv` beside `Film.mkv`) never does. One that fits two versions goes with one of them, and the output says which; one whose name is taken there stays and is named. A video whose folder cannot be listed for them is not moved and counts as failed
  - What was watched of a file that Plex lists already, its rating, labels and playlists go with it to the new item (as with `--naming`): `--redo`, a recording watched before it was sorted, a consolidated wrapper. Without Plex such a file is not moved, and the run ends there. Files of different episodes that Plex lists as one item all move in one run, each with what was watched of that item
  - Implicit Plex scan: on non-dry runs where files were moved or sorted, triggers a Plex scan, waits for completion, and refreshes `my-plex` cache automatically for every affected library. A library whose scan cannot be triggered (Plex unreachable after its retries) is owed one: the run goes on, says so in one line (`WARNING: <library> is owed a Plex scan -- its trigger failed (<reason>); the next --sort-new triggers it`) and keeps the name in `~/.my-plex/owed-scans`; the next non-dry `--sort-new`, with files to sort or without, triggers it (`owed a scan, files were moved there without one: <library>`). The debt is written before a library's first move, so a run killed before its scan leaves it too.
  - A file that could not be moved is named in an ERROR line, the others are sorted, and the run ends with exit status 1. No move replaces a file, not even one that appeared a moment before.
  - One at a time: a second `--sort-new` for the same server, from another machine too, waits until the first has ended and says so, else both could give one number to two files. The lock (`~/.my-plex/sort-new.lock` on the server) ends with the run that holds it, however that ends; `--dry-run` takes none.
  - **`SORT_NEW_SCAN_LOCATIONS`** (default `['.', 's0x', ',new']`) — list of paths to scan inside each series dir (series libs) or each library root (movie libs). Each entry is either a string path or `(path, 'touch')` / `(path, 'touch-all')` — `touch` leaves a zero-byte placeholder with the moved file's name so external auto-downloaders see "already taken"; `touch-all` extends that to sidecars too. An empty file in such a location is a placeholder: it is never sorted or moved.
  - Scoped: `my-plex lib4 --sort-new --dry-run` or `my-plex 'Tagesschau' --unsorted --fix`; a series is found as `--get-episode-infos` finds it (key, title or original title, or, when Plex has none, the name of its folder, whatever the case, umlauts, punctuation or a `[...]` at the end), and a name that fits several is an error
  - A new series: `my-plex '<title>' --sort-new` with a title that fits no series creates its folder. The title, the library, the path and a series called similarly, if there is one, are shown, and at a terminal it asks once; `--yes` creates it, `--no` does not. Without a terminal and without either nothing is created and an ERROR line names the series; not created is exit status 1. `--dry-run` asks and creates nothing. `LIBRARY_FOR_NEW_SERIES` (default `''`) names the library; without it the only library of series is taken, and with several the question is which one (`--yes` then creates nothing).
- **Absolute numbering** detection (e.g. filename "101" → S01E01)
- **Renumber episodes** (`--renumber`) — detect and fix incorrect S0xE0x numbering in filenames
  - Scraped data (TMDB/TVDB/fernsehserien.de) is the ground truth, the series' `episodes.tsv` as it is now: a number is wrong when that list is complete and has the day in the filename under another single episode. A file's place in its season proves nothing, as an episode before it may be missing
  - Of two films of one day the hour in the name (`_21.01.12_11-15_`, `[11h15]`) says which one is in the list: the one nearest to the hour of the series' other days. One that began more than 90 minutes from it, a repeat or a special, gets no number of that day from `--renumber`, `--rename`, `--naming` or `--sort-new --redo`; `--renumber` counts them, `-V` names them
  - `--renumber --fix` changes that number and nothing else in the name; a name without a number is made from the `RENUMBER_NAME_PATTERN` config. The file stays in its folder; where the season changes, `--sort-new --redo` instead gives the number and moves it. What was watched of the file goes with it, as with `--naming`, so Plex must be reachable: without it nothing is renamed. `--naming --revert` takes the new names back
  - No command that renames drops what a name says of its broadcast -- its episode, its day and hour, its `[labels]`: a day, hour or label that the pattern of `--rename` or a `--naming` template does not show goes to the end of the name (`2021-01-12 [18h00]`). A title they write is that of the number in the name: Plex's, or the list's where Plex has the file under another number
  - `--renumber --fix --try` for dry-run preview
  - `--renumber --plex` shows Plex metadata numbering issues (replaces `--episode-numbering-issues`)
  - Scoped: library, series, season, or single episode

### Disk Map (Metadata Markers)
- **Bidirectional sync** between Plex metadata and filesystem markers
  - `--plex2disk` — sync Plex metadata → disk (add `[marker]` tags to filenames/directories). A non-dry run that renamed something triggers a Plex scan of each affected library and refreshes the cache; a library whose scan cannot be triggered is owed one, as with `--sort-new` (the same WARNING and `~/.my-plex/owed-scans`; the next non-dry `--sort-new` triggers it). `--force` makes Plex decide: a marker Plex has no value for is removed, one you wrote yourself too
  - `--disk2plex` — sync disk markers → Plex (push the watched status back; the cache is set with it). A marked season or series folder is pushed as its episodes: those Plex has not watched yet get the folder's date, those it has keep their own. The nearest marker decides: an episode's own file name before its season's folder, that one before its series'. A dated watched marker (`[vu@YYYY-MM-DD]`) writes its date into the Plex database, so with one pending and `PLEX_DB_PATH` empty the run stops after the plan, before Plex is changed. `--force` makes the disk decide: a movie or episode watched in Plex, with no marker where `--plex2disk` would write one, is marked unwatched
  - `--plex-disk-sync` / `--sync` — bidirectional: disk→plex first, then plex→disk; it ends by saving what only Plex's database knows, though one of the two failed; see [Saving](#saving-what-only-plexs-database-knows---plex-save---plex-restore)
  - **Invariant (v2.69):** sync touches FILENAMES / PATHNAMES only — never the bytes of your media files. Container audio-track tags, codecs, container format are explicitly OUT of scope. For file mutation, use the explicit commands: `--no-audio-language --resolve` (rewrites container audio-track tags via mp4box / mkvpropedit), `--remux` (repackage container, no re-encode), `--reencode` (re-encode streams).
  - `--remux` — stream-copy outdated-container files (e.g. `.avi`) to `.mkv`, attaching the resolved audio language as track metadata. Default: PREVIEW only; `--yes` commits. Combine with `--no-audio-language` to bulk-fix files where Plex has no audio language yet (e.g. German DVR recordings with `[TVOON]` filename hints).
  - **`layout:` scope token** (v1.20) — orthogonal to `type:`. Where `type:` filters by what Plex catalogued an item as, `layout:` filters by what the FILESYSTEM thinks each top-level library entry looks like (its on-disk shape). Surfaces mis-classification: `layout:movie`, `layout:series`, `layout:season`, `layout:episode`. First call builds an in-memory classification index via ONE bulk `find -maxdepth 2` per library; subsequent lookups O(1). Use with `--mv-to` to relocate mis-shaped content: e.g. `my-plex --mv-to lib6 lib2 layout:series` moves series-shaped folders out of a Movie library. When `layout:` returns 0 items, the folder isn't in Plex's index at all — use `--unrecognized` for that case.
  - **PURE `type:` semantics** (v1.20) — `type:series` returns ONLY Series Plex objects, `type:season` ONLY Seasons, `type:episode` ONLY Episodes, `type:movie` ONLY Movies. No auto-expansion. For action commands needing file-owners, use `type:episode` (or pass an explicit `Series:NNN`/`Season:NNN` cache key, which auto-expands as before).
  - `--unrecognized` / `--alien` (v1.11) — list top-level entries in each library rootpath that Plex DB does NOT have a `media_part` for. Catches download leftovers (`.tmp`/`.part`), folders Plex couldn't match (wrong agent, name confusion), or content dropped at a library root that Plex never indexed. Particularly useful in Movie libraries that accidentally contain Series-shaped folders (`show.s01e0X.*` patterns) which Plex's movie matcher rejected. Detection rule: Plex DB authoritative (queries `media_parts.file`). Also integrated into `--problems`. Synonym: `--alien`.
  - **SCOPE is universal** (v1.9 → v2.0) — there is ONE scope syntax in my-plex, used identically by every SCOPE-taking command (`--list`, `--mv-to`, `--remux`, `--plex2disk`, `--disk2plex`, `--rename`, `--renumber`, `--reencode`, `--broken`, `--unmatched`, `--unsorted`, `--mismatched`, `--missing`, `--coverage`, `--problems`, `--unrecognized` — and any future verb). SCOPE can be a library name (a bare word that names a library in the cache, unless it is a type shortcut — `movie`, `movies`, `series`, `show`, `shows` — `watched` / `unwatched` or a field name such as `title` or `year`: then write `library:NAME`; any other bare word is a title search), cache key, full filepath, title search (title or original title; a series or season found by it stands for its episodes too, as its key does), or filter expression (`type:series`, `layout:series`, `lang:fr`, `country:france`, `original_lang:de`, `year>2020`, `bitrate>2`, etc.). It stands before or after its command: `my-plex Tagesschau --renumber` is `my-plex --renumber Tagesschau`. Multiple tokens **AND-combine**: e.g. `my-plex --mv-to lib4 lib1 original_lang:fr` resolves to "every originally-French movie currently in `lib1`" and moves them. Write your query once, plug it into the verb. See `my-plex --help scope`.
  - **Original-language backfill** (v1.8; folded into `--update-cache` in v3) — the tail of every `--update-cache` fills the `original_language` field on cached Movies / Series from the TMDB API, when `TMDB_API_KEY` is set; without the key it is skipped silently. Each item is fetched once: the value stays in the cache while Plex keeps the item matched to the same TMDB id, and is fetched again after a rematch to another. The backfill powers the `original_lang:` / `originallang:` / `original_language:` filter tokens, which distinguish "in French audio (possibly dubbed)" from "originally in French" — e.g. an Italian movie dubbed to French has `audio_languages=['fr']` but `original_language='it'`. Companion token `country:` (no backfill needed; data already in cache) accepts ISO 3166-1 alpha-2 codes (`country:fr`) AND English names (`country:france`, `country:united_states`). Language tokens accept ISO 639-1 codes (`original_lang:fr`) AND English names (`originallang:french`). Use `--help original-languages` for details.
  - `--mv-to` / `--move-to` — move Plex media to another library. Usage: `--mv-to DEST_LIB [SCOPE]`; the `-to` suffix says the FIRST argument is the destination. Accepts every Plex type in the cache: **whole Series** (`Series:NNN` → expands to all seasons + episodes), **whole Season** (`Season:NNN` → expands to all its episodes), **single Episode** (`Episode:NNN`), **Movie** (`Movie:NNN` — all versions), **whole library** (library name), title search, full filepath, or omitted = global (every Movie / Episode currently in another library). A movie's own folder moves whole (one that also holds another item's file is not its own: that file stays); beside any other video its sibling files (`.nfo`, `.srt`, …) move too, `X.srt` beside `X [marker].mkv` included; one whose name is taken there stays and is named, and a video whose folder cannot be listed for them is not moved and counts as failed. Duplicate detection in DEST_LIB by Plex title + originalTitle + year (none on both sides counts as the same), an episode also by its series and number — interactive prompt, one key: `[r]eplace this / [s]kip / [R]eplace all / [S]kip all / [q]uit` (the moves done stay, and are finished as below), or `--force` to auto-replace. Replacing puts the duplicate into the trash wherever it lies in DEST_LIB: a movie's own folder whole, any other video with the files named after it; when something else is in the way or shares its file (a double episode), nothing is trashed, the item is not moved, and an error says why. Default: PREVIEW only; `--yes` commits. After moving, triggers Plex library scans on source AND destination so Plex re-indexes the files (it assigns new IDs for cross-library moves), refreshes the cache with them, gives the moved items their watched state, rating, labels, collections and playlists back, and prints a SUMMARY and the path of its log.
- **4 scopes**: media files, movie directories, series directories, season directories
- **Python expressions** for marker values — fully configurable, no hardcoded labels
- **Merge strategies**: `newer` (compare timestamps), `plex` (Plex wins), `disk` (disk wins)
- **Legacy migration** — automatically converts old `[vu@TIMESTAMP]` markers to new system
- **Sidecar tracking** — JSON file tracks which markers were applied to each file/directory. `--plex2disk --strip` removes them again and keeps the marks you wrote yourself. A watched marker goes only from the very file or folder my-plex wrote it on (known by a file's inode, size, mtime and ctime after my-plex's rename, a folder's inode and time of birth): on a recording replaced, renamed or changed since, or taken over from a duplicate, it stays and is named, with `--force` too

### Cache Architecture
- **Three-tier data access**: Cache → Plex DB → Plex API
- **Cache-first design** — all read commands work offline from pickle cache
- **Direct database access** via SSH — 60x faster than Plex API for bulk operations
- **Incremental updates** — only refreshes changed libraries
- **Checkpoint/resume** — cache updates survive interruptions; a checkpoint older than the cache (something saved the cache after it) is removed, not resumed, and the update starts from the cache
- **Lock-free reads** — only a command that writes the cache takes its lock (`LOCK_FILE`); reading needs nothing writable, since every write of the cache is a temp file and a rename, so `--info` and every list work where `~/.my-plex` is read-only
- **Library locations cached** — root paths stored for offline directory operations

### Search & Info
- **Flexible search** (`--info`) by Plex ID, cache key, filepath, or partial title
- **Filepath fallback** — when title search fails, searches directory names (catches Plex mismatches)
- **Detailed item info** with metadata, file versions, external IDs, ratings
- **System overview** — cache status, server stats, library summary

### Operations
- **Library scanning** (`--scan`) — trigger Plex filesystem scans, wait for completion
- **Configurable scan behavior** — `AUTO_SCAN_PLEX_LIBRARIES_ON_UPDATE_CACHE` controls whether `--update-cache` auto-scans
- **File operations** — trash, rename, move with automatic alternative path resolution
- **Label management** — add/remove labels with scope support (single item, title, or entire library)
- **Watch status** (`--set-watched`, `--set-unwatched`, `--set-view-offset`) — mark a movie or an episode; a season or series is marked as its episodes, and those already watched keep their date
- **Look first** (`--try`) — `--rm`, `--del`, `--refresh`, `--set-watched`, `--set-unwatched`, `--set-view-offset`, `--set-user-rating` and `--clear-user-rating` of an item, and what changes a collection or playlist, say what they would do: nothing is trashed, Plex is told nothing, the cache stays as it is
- **Playlist management** — create, modify, delete playlists
- **Saving what only Plex's database knows** (`--plex-save`, `--plex-restore`) — where each account stands, playlists, collections, ratings, edits, in a few files beside the media, and back into a new database; see [Saving](#saving-what-only-plexs-database-knows---plex-save---plex-restore)
- **Installing** (`--install`, as root) — the firewall rules my-plex needs and the ssh Host entry it connects through, and on the Plex server the nightly re-encode LaunchDaemon; see [Installing](#installing---install-as-root)
- **Re-encoding** (`--reencode --resolve`) — encode what is labelled `[reencode]`, checked before it replaces the original, in a nightly window; see [Re-encoding](#re-encoding-what-is-labelled---reencode---resolve)
- **Intro and credits detection** (`--intro-credits-detection [WHEN]`) — show when Plex looks for the intro and the credits of new videos, or set both: `scheduled` leaves it to Plex's nightly maintenance, where `asap` also starts one at once for every new or renamed file
- **`--test-mail`** — one mail through `MAIL_CMD`, the call every warning takes; exit 75 when it could only be queued

### Output control
- **`-V` / `-VV`** — more detail for the reader; **`-D` / `-DD`** — diagnostics
  for debugging my-plex itself. Two independent axes; `-D` implies `-V`.
- **`-Q` / `--quiet`** — prints **nothing** on stdout: no progress, no summary,
  and no result either, so do not pass it to a command whose output you came
  for. Errors and warnings stay on stderr, so an unattended caller mails the
  failure and nothing else:

  ```bash
  my-plex -Q --update-cache            # cron: silent unless it fails
  my-plex -Q --sort-new --resolve -Y   # -Y answers the confirmation in advance
  ```

  It redirects file descriptor 1, not just Python's `sys.stdout`, so output
  from the `ssh` and `ffmpeg` children is silenced with everything else. `-V`
  or `-D` overrides it, including against a `QUIET` pinned in the config. A
  command that would ask a yes/no question refuses under `-Q` rather than wait
  on an invisible prompt — answer it with `-Y`/`--yes` or `-N`/`--no`.

### Re-encoding what is labelled (`--reencode --resolve`)

`--reencode` lists what needs re-encoding; `--reencode --mark` labels the same
files `[reencode]` on disk: a movie, season or series folder when every cached
file below it needs it, else the single file with its `.srt` / `.nfo`. With
`REMOVE_EXISTING_LABELS` (in `PROBLEMS2DISK`) the other `[labels]` of that name go,
never the watched mark (`[vu@2026-02-14]`), and none where the name left is another
file's or folder's. Ctrl-C finishes the rename in hand, saves those done to the cache,
has Plex scan their folders and exits 130. A path that
contains one of `REENCODE_EXCLUDE_FILEPATH_CONTAINS`, in upper or lower case
alike, is neither listed nor labelled.
`--reencode --resolve [SCOPE]` encodes everything labelled:

- **What it takes:** every video file under a labelled folder, and every
  labelled file, from the cache's `ondisk_labels_index` -- nothing is read
  off the disk to find them -- newest download (Plex's `addedAt`) first.
  Before it plans, it refreshes the cache when a library's `updated_at` in
  Plex is past the cache's, as `--mv-to` and `--sort-new` do (not under
  `--try`), so a file renamed since the last `--update-cache` is taken
  under its current path.
- **By hand, on any path:** `my-plex --reencode --resolve <PATH>` takes a
  video file or a folder -- every video file under it, to any depth --
  labelled or not, and encodes it NOW, ignoring the schedule. The path may
  be in any of its `ALTERNATIVE_ROOTPATHS` forms.
- **How:** my-handbrake's `reencode` preset, writing to `<TMP>`, on the Plex
  server -- here when the Plex database is here (a Full Disk
  Access launcher's grant reaches no ssh session), else over ssh. `<TMP>` is
  hidden in the same folder, `.<name>.reencode.UNFINISHED.mkv`, so Plex
  never picks up a half-written file.
- **The check before the swap:** the new file's duration matches the
  original's within 2 seconds, and its last packet reaches its end with no
  error (ffprobe). A file that fails is trashed; the original stays,
  labelled, and the failure is printed (`ERROR <code> [1]`) and logged.
- **An encode that is not smaller** than its original, by both files' sizes on
  the disk, is trashed and the original kept: re-encoding an already small file
  can triple it. The original loses its label, so no later run encodes it
  again; it is no failure (exit 0, no mail), and the log line gives both sizes.
- **The swap:** the checked, smaller encode is renamed `.<name>.reencode.DONE.mkv` and
  flushed to disk (over ssh: `sync`), the original is removed for good -- not
  trashed: a night's originals, ~1 GB each, would fill the Trash -- and the
  encode takes the original's name, as `.mkv` and without ` [reencode]`; its
  `.srt` / `.nfo` follow. An original that cannot be removed stays, labelled,
  and its encode is trashed. In that order, a power cut at any point leaves
  the original or the checked encode, never neither: the next run trashes a
  DONE file whose original is still there (labelled, it is encoded again), and
  finishes the swap of one whose original is gone. It looks for DONE files on
  the disk, in all libraries: the cache may no longer name a film whose
  original is gone, or name it without the label. A name already taken by
  another file stops that file before it is encoded. A labelled folder loses its label at
  the first file done under it, and the files under it not encoded yet carry
  the label instead -- so a series cut off by the window is taken up where it
  stopped.
- **The cache** follows each swap and is saved at once (temp file + rename),
  so a cut later in the night loses nothing; Plex scans each folder a swap
  changed, that folder alone (`section.update(path=)`) -- also when its
  "Scan my library automatically" is on, whose disk events may never come.
- **The log:** `~/.my-plex/logs/reencode_resolve_<TS>.json`, one record per
  file (sizes, time, result); my-handbrake's output beside it
  (`.handbrake.log`).

**The window and the load.** A run with neither `--now` nor a path starts
new files only inside `REENCODE_SCHEDULE` (cron's five fields: `30 18 * * 1-5`
is 18:30 Monday to Friday) for `REENCODE_DURATION` (`6h`). A file started
inside the window runs on to its end, whatever the clock; a sleep suspends
it and it goes on at the wake. A power cut ends it with no warning -- on a
machine whose plug cuts the power at night, that is how a late encode
normally ends -- and the next run's first step takes up what it left, where
no process has the file open (`lsof`): in the folders of the files it encodes
a half-written `.<name>.reencode.UNFINISHED.mkv` is trashed -- its original
was never touched, keeps its label, and is encoded again from the start --
and a checked `.DONE.mkv` is handled as above. SIGTERM -- a restart, a
`launchctl` stop -- stops the encode: the temp file is trashed, the original
kept with its label, a record logged (`stopped: SIGTERM`), exit 143. No new file starts while Plex transcodes a
stream or download -- Plex's own background loudness and intro/credits
detection jobs are ignored (it looks again every 5 minutes, naming the PID and
what it transcodes). Each finished file records its speed
in `~/.my-plex/reencode-speed.json`, which `--try` and the window-end log
line use; only failed files send a mail at the end through `MAIL_CMD`
(`my-mail warn "<SUBJECT>"`, the body on stdin). `--test-mail` sends one mail
through that very call and fails -- exit 75 -- when it could only be queued.
`--try` prints the plan.

```
$ my-plex --reencode --resolve --yes
>>> 3 file(s) labelled [reencode] -- window 18:30-00:30, about 2h10 of work at 4.1x
>>> Episode:63767 Season 01/une.serie.s01e01 [reencode].mkv  (1.4 GB, 44:02)
    > done in 10:51 -- 1.4 GB -> 610 MB; checked: duration 44:02 = 44:02, ends cleanly
    > renamed: une.serie.s01e01.mkv; original removed; folder label removed: Une Serie (moved onto 1 file(s) not encoded yet)
    > waiting: Plex is transcoding (Plex Transcoder pid 4711, stream: une.serie.s01e01.mkv) -- next look 21:15
>>> Episode:63768 Season 01/une.serie.s01e02 [reencode].avi  (104 MB, 44:10)
    > done in 10:40 -- original kept: its encode is not smaller (104 MB -> 310 MB), and trashed
    > label removed: une.serie.s01e02.avi
...
>>> SUMMARY: 2 encoded (12.6 GB -> 5.45 GB), 1 original(s) kept, the encode not smaller
    > log: ~/.my-plex/logs/reencode_resolve_20261115_183000.json
```

**The nightly job.** `my-plex --install`, as root on the Plex server, also
writes and loads the LaunchDaemon `REENCODE_DAEMON_LABEL`: it starts
`my-plex --reencode --resolve --yes` at every time `REENCODE_SCHEDULE`
expands to (launchd has no cron syntax: one `StartCalendarInterval` entry
each), with `ProcessType Background`; each encode runs under `nice -n 20`,
which HandBrakeCLI inherits, so it gives way to Plex and everything else (the
job's background priority alone left HandBrakeCLI at ~280% of a core beside
busy work). Each run's output, stdout and stderr, appends to
`~/.my-plex/logs/reencode.launchd.log` of `RUN_AS_USER`, each run opening with
`>>> --reencode --resolve <date time>, my-plex <version>`. launchd opens that
file as root, so a file it creates is root's and the user can neither trash
nor truncate it: `--install`'s user half makes it `RUN_AS_USER`'s -- creates it
first, or copies one found someone else's into a file of the user's, renamed
over it. Media on an external volume need Full Disk Access, which a launcher
holds -- e.g. one built by `my-fda create` to run my-plex as `RUN_AS_USER`,
granted by `my-fda add`: name it in `REENCODE_LAUNCHER` and the LaunchDaemon starts it,
as root, and it becomes the user. Unset, the LaunchDaemon starts my-plex as
`RUN_AS_USER`. Where the job's PATH finds `MY_LOAD` (site config, default
`my-load`), the job carries `--cpu-budget`: each run first becomes `my-load run
--cores 0 --priority 1 "my-plex --reencode --resolve --yes" -- my-plex ...`, so
it waits while my-load's CPU budget is overrun or a run of priority 1 or more
is ahead -- a test suite (priority 5) goes first, as it gates a release someone
waits on, and the encode can wait an evening -- and `my-load budget -V` lists
it while it runs. A budget that does not answer starts the
run at once, with a `WARNING: --cpu-budget: started at once, outside my-load's
CPU budget -- <why>`; `MY_LOAD` empty, or not found, writes the job without
the flag, and `--install` says so. The plist names its owner in a comment after the DOCTYPE
(`<!-- installed by my-plex install (root) on <host>, <time>: generated, build <id> -->`), so a deployment tool that reports
jobs nobody installed knows it is my-plex's.

### Saving what only Plex's database knows (`--plex-save`, `--plex-restore`)

If Plex's database breaks, the films are still there; where you stand in
them, the playlists and the collections are not. `my-plex --plex-save`, and
every `--sync` at its end, writes them into `PLEX_SAVE_DIR` on the Plex
server, by default the folder that holds every library's folders:

| File | Holds |
|------|-------|
| `,plex.watched.json` | per account: what is begun, with its position (time and percent) and when it was last watched; the episode each series is at; what is watched, how often, and its rating |
| `,plex.history.json` | every single view: who, what, when, on which device |
| `,plex.lists.json` | playlists in their order; collections, their members and labels |
| `,plex.libraries.json` | the libraries with their folders and settings, the accounts, the devices |
| `,plex.items.json` | what was changed by hand (titles, sort titles, posters, labels, matches, ...), the streams chosen, and every item's guid, files and date added |
| `,plex.images.zip` | the images uploaded, the subtitles downloaded |

- Every entry names its film, episode or track by its file's path and by
  Plex's guid; Plex's own numbers differ in a new database.
- The files are replaced all together or not at all. A save that holds much
  less than the files do replaces nothing: ERROR 00194 names what went
  missing. When that is right, `trash` the six files and save again.
- They tell who watched what, so only their owner can read them (mode 0600).
- What is watched stands in the file names too (`--plex2disk`'s markers);
  they hold the day, these files the account, the time and the count.

**Restoring**, on the Plex server:

1. Make the libraries in Plex, with their old names and folders, and let Plex
   scan them.
2. Quit Plex Media Server; `--plex-restore` refuses while it runs.
3. `my-plex --plex-restore --dry-run`, then without `--dry-run`. It copies the
   database first and names the copy.
4. Start Plex Media Server, then `my-plex --update-cache`.

`--plex-restore DATABASE` writes into that file instead, a copy to try it on.
What the database has already stays, the newer position too, so a second run
changes nothing. An item is found by its file first, then by its guid. Of
what finds no item the first ten are printed and all are in the log it names.

**Tried** on 2026-12-30 with a copy of a real database, emptied of all this and
its items renumbered: 225 of 246 begun films and episodes came back with their
positions, 5600 of 5644 watched ones, 8208 of 8247 views, all 4 playlists in
their order, 102 collections, 780 edited items, 43 images and 124 subtitles.
The rest belonged to items the old library no longer held. Not tried: a
server started on the restored database.

**Not brought back:**

- a match changed by hand: listed, to be made again with Plex's Fix Match
- libraries: only you can make them (step 1); the file holds their settings
- the rule of a smart playlist or a smart collection: make it again in Plex
- genres, actors and the like edited by hand, and a poster picked from those
  Plex offers
- anything of an item without a guid of its own (a home video, an unmatched
  film) whose file is gone or renamed

**Not saved:** the server's own preferences (Plex keeps them outside its
database), its statistics, activity log and play queues, and what it works
out from the files again: intro and credits markers, voice activity,
thumbnails.

### Remote Operation
- **SSH-transparent** — reads and writes episode data on the Plex server via SSH
- **No mount required** — works without mounted volumes (SSH fallback for all file I/O)
- **Path resolution** — automatic translation between server and local paths via `ALTERNATIVE_ROOTPATHS`

## Installation

```bash
# Clone my-term and my-plex into one folder, and add my-plex to PATH
git clone https://github.com/Tormen/my-term.git
git clone https://github.com/Tormen/my-plex.git
ln -s "$(pwd)/my-plex/my-plex" /usr/local/bin/my-plex      # or anywhere in your PATH

# Configure
my-plex --create-config ~/.my-plex.conf      # Write default config to file: mode 0600, never over an existing file
# Or: my-plex --create-config > FILE   # the template on stdout: the redirect overwrites a file there, with the umask's mode
# Beside --create-config only -V, -VV, -D, -DD, and -Q only with FILE: any other word is refused
# Edit ~/.my-plex.conf with the Plex token; the Plex server's ssh address
# (see "Installing" below) and its database path, PLEX_DB_PATH
# (see "Configuration"), go in the site config
# See the files read and each key they set:  my-plex --config

# Then, in a root shell: the firewall rules, and the ssh Host entry as you
my-plex --install
```

Nothing else to install by hand: `my-plex` is a launcher of a few lines that
finds its three modules beside itself -- `my_plex_boot.py`, which decides who
runs and in what interpreter, `my_plex.py`, the tool, and `my_term.py`, which
draws every key prompt (a link to `../my-term/my_term.py`, of
[my-term](https://github.com/Tormen/my-term)) -- and on its first run it
- creates its own virtualenv (`~/.python.venv/my-plex/`) with the stdlib
  `venv` module and re-executes itself inside it,
- installs its one dependency there (`plexapi`),
- writes its zsh completion to `~/.zsh/completions/_my-plex` and adds the
  `fpath` line to `~/.zshrc` once.

None of that is an install step: each happens when needed, on every run,
whether or not anyone said `--install`. `--help` and `--version` answer
without any of it, so they work on a machine with no virtualenv and no
network.

The launcher is there so that `my_plex.py` is IMPORTED, and its bytecode cached:
deployed, every start after the first loads it instead of parsing the module
again. A deployed copy (`lib/my-plex/`) that finds no current bytecode for
the Python running it -- none, or bytecode of an older `my_plex.py` -- says so
in one line on stderr; root's `my-rollout go` compiles it.
So `my_plex.py` is not a command: started directly (`python3 my_plex.py ...`)
it refuses and names the launcher. A launcher whose modules are missing --
beside it or in `../lib/my-plex/` -- says that in one line too.

### Installing (`--install`, as root)

`--install` is the one my-plex command that runs as root. It does the one
privileged thing, then hands over to an ordinary run as the user my-plex
belongs to (any other user runs `--install` as themselves, for the ssh
`Host` entry alone):

```bash
my-plex --install       # in a root shell, or a rollout step with `# user: root`
```

**As root: the firewall rules**, written through `my-little-snitch`, for
every remote my-plex connects to: `api.themoviedb.org`, `api4.thetvdb.com`
and `www.fernsehserien.de`, which it fetches from; `pypi.org` and
`files.pythonhosted.org`, where pip fetches the venv's two dependencies; and
the Plex server, both its API and its ssh endpoint. Behind an interactive
firewall the first connection to each is held behind an alert, and a
scheduled run has nobody to answer it -- without its rule, pip would be held
in the middle of the very first run. `my-plex --help install` lists them
all, from the one list the rules are written from. In this order:

1. `python3` is 3.10 or newer, or an ERROR names the one found.
2. **Two rules per remote**: one naming the program that connects -- Python,
   or `ssh` for the ssh endpoint -- and one for `any` process connecting via
   it. Each rule's **owner** is `RUN_AS_USER` from the site config, else
   `MY_USER` from the site file (`/LINKS/default/site.conf`, this machine's
   main user), else the user who ran sudo -- never root, who only writes them -- under that user's
   own name, as the firewall lists it (`ME` or an alias names user `me`, and
   its denies are `me`'s). With none of them, or
   with a name that is root or no user of this machine, it is an ERROR.
   A stored **deny** that would beat a rule is removed by my-little-snitch's
   own `allow go`, in the same change and under its backup; the run repeats
   its lines about denies -- one removed, or one it leaves and how to
   remove it -- under the remote.
3. On the Plex server, **the reencode LaunchDaemon** (see the nightly job).
4. **The API keys**: with `API_KEYS_RECORD` set (site config), that user
   gets a copy of root's record of `TMDB_API_KEY` and `TVDB_API_KEY` at
   `DATA_BASE_DIR/<user>/my-plex/api-keys` (0600), rewritten only when it
   differs. No record on this machine is said in one line. The keys are
   counted, never printed.
5. **The drop**: `su -l <that user>`, so the rest runs as that user in a
   fresh login -- that user's HOME and PATH, nothing of root's environment --
   given the config root read when one was named.

A failure in 1-4 is an ERROR, and nothing is handed over. Root builds no
venv and writes nothing into its own home. As root, `--install` takes only
`--config FILE` and `-Q` beside it: root hands over `--install` alone, so
anything else would silently not run, and is an ERROR instead.

**Where each rule's remote comes from.** The ssh endpoint's host and port
are those of `PLEX_DB_REMOTE` -- never the ssh alias, which a firewall cannot
resolve, which root's ssh would look up in root's own ssh config, and which
does not exist yet on a fresh machine. The Plex API's is `PLEX_API_REMOTE`,
`'host[:port]'` (port 32400 when none is given): the server's address
without its token. As root no other key names it, because the token -- and
with it `PLEX_URL` and `PLEX_XML_URL` -- belongs in each user's own config;
without `PLEX_API_REMOTE`, root writes no API rule and says so. The rule
carries its port, because 32400 is not the default a rule assumes. For a
`*.plex.direct` server it names the **domain**: that host name carries the
server's own LAN IP, so a rule naming the host would stop matching -- back
into an alert -- the next time that IP changes. A bare IP becomes an
address rule, any other name a host rule. So a user's `PLEX_URL` (or
`PLEX_XML_URL`) must name the server as `PLEX_API_REMOTE` does: a bare IP
where the rule names the plex.direct name matches no rule, and the firewall
holds every connection unanswered. Where the firewall tool is there, the
user half of `--install` and every connect to Plex print a `WARNING` naming
both and the URL to set.

**What root reads.** The site config alone, or a file named by
`$MY_PLEX_CONFIG` or `--config` -- each only as [Configuration](#configuration)
says root reads a file (a config under `/tmp` is refused). The keys of
`--install` belong in the site config; Configuration names them.

**Then, as that user: the ssh `Host` entry**, and nothing else. Every DB
query, file move and ffprobe runs `ssh <PLEX_DB_REMOTE_HOST>`, an alias; on
a machine where nobody wrote that alias by hand, each of them fails with
`Could not resolve hostname`. `--install` writes it from the site config:

```python
PLEX_DB_REMOTE = 'user@192.0.2.10'                              # or user@host:2222
PLEX_DB_REMOTE_IDENTITY = '~/.ssh/keys/plex-server,id_ed25519'  # optional
```

- `PLEX_DB_REMOTE` is the Plex server as you would reach it with ssh, the
  `user@host[:port]` you would type at a prompt; it becomes the block's
  `HostName`, `User` and -- with a `:port` -- `Port`. `--install` needs it,
  as the one thing it cannot invent: without it, root's half and yours each
  stop with an ERROR naming the config files read, before any rule or ssh
  file is written. Every other command still runs from defaults.
- `PLEX_DB_REMOTE_IDENTITY`, optional, names the key that logs in there when
  it is not one of ssh's default keys (`~/.ssh/id_ed25519`, `id_rsa`, ...):
  the block names it as its `IdentityFile`. `~` is each user's own home, so
  one value serves every user of the site. A key file that is not there
  stops the ssh half before any ssh file is written -- root's rules, written
  before the hand-over, stay; unset, the block names no key and ssh offers
  yours.
- `PLEX_DB_REMOTE_HOST` is the alias's name, `my-plex` by default -- the
  same on every machine, the entry `--install` wrote. Change it only if that
  name is already yours for something else.

It writes `~/.ssh/my-plex.conf`, a file it owns entirely, and ONE `Include`
line at the top of `~/.ssh/config`: ssh reads no other file in `~/.ssh` by
itself, so that line is what makes the block count. Both files are written
as a temp file renamed over the original -- a symlink followed to its
target, its mode kept -- so no ssh reads half a file. What it finds decides
the rest; `ssh -G <alias>` answers what the alias resolves to and connects
to nothing:

- the alias does not resolve, or `~/.ssh/my-plex.conf` gives it older
  values: that file is (re)written -- options carried over into it are
  kept -- and the `Include` added when missing;
- it resolves to exactly what the config says: nothing is written, and the
  values compared are printed;
- a `Host` block you wrote by hand in `~/.ssh/config` answers for it: that
  block is **moved** into `~/.ssh/my-plex.conf`, keeping every option
  my-plex does not generate (`ProxyJump`, `SetEnv`, an `IdentityFile` when
  `PLEX_DB_REMOTE_IDENTITY` is unset), with its old lines kept there as a
  dated comment -- so no machine stays configured its own way;
- it **stops** with an ERROR, nothing moved or written, where moving would
  mean guessing: the block names another host, user or port than
  `PLEX_DB_REMOTE` -- or another key than `PLEX_DB_REMOTE_IDENTITY` -- and
  only you know which is right; its `Host` line names other aliases too; or
  the alias resolves from somewhere my-plex does not edit (another
  `Include`, `/etc/ssh/ssh_config`, a `Match` block).

On the Plex server itself, `PLEX_DB_REMOTE` names one of the machine's own
addresses, where nobody ever logged in by hand: known_hosts has no key for
it, and a BatchMode login ends in `Host key verification failed`. There
`--install` adds the machine's own public host keys, read from
`/etc/ssh/ssh_host_*_key.pub`, to the known_hosts file ssh uses for the
alias, under the name ssh looks up (`[host]:port` off port 22) -- except a
key type that ssh does not accept (`ssh -Q key`: ssh-dss since OpenSSH 10),
which would only be a dead line. Nothing comes from the network, so no key is
taken on trust. For an address of any other
machine nothing is recorded: its key comes from a login.

It ends with one real login, `ssh <alias> true` in BatchMode, and prints its
exit code: resolving proves nothing about a key. A failed login is an ERROR.

The run root hands over also rebuilds a venv that was built from another
Python minor, saying so in one line: root has just written rules naming this
`python3`, and to the firewall another minor is another program. A
`--install` you start yourself rebuilds nothing.

**Without `my-little-snitch`** -- no file at `LITTLE_SNITCH_CLI`, which
defaults to `/LINKS/sbin/my-little-snitch` -- there is nothing for root to
write: `--install` needs no root, runs as you, writes no rule, names the
hosts to allow in whatever firewall you run, and writes the ssh `Host`
entry. With it, a `--install` you start yourself writes the ssh `Host` entry
alone, says in one line on stderr that the firewall rules need root
(`littlesnitch` refuses anyone but root, even to list; `my-plex --install`
in a root shell writes them for `RUN_AS_USER`, and the line names that user
-- "not for you" when it is someone else, whose rules they then are), and
exits 0 when the entry is in place -- so a second user of the machine, whom
root does not hand over to, gets the entry this way.

**Which Python the rules name.** The fetches use `urllib.request`, so the
interpreter opens the socket and is what a firewall sees. Root names the
base `python3` the launcher runs under, never a venv's: it exists before
any venv does, and a rule for a path that does not exist is refused. It is
the same rule either way: Little Snitch stores the Homebrew `Python.app` both
paths resolve to, its version folder as a `*` (seen on horse, 2026-11-13: the
base and the venv path both give the one stored rule). Two
consequences: the rules also cover other scripts run by that Python -- there
is no narrower form for a Python script -- and a Python minor upgrade needs
`--install` again, because `python@3.16` is another program than
`python@3.15`.

**Why two rules per remote.** Little Snitch attributes a connection to the
app *above* Python and calls Python the **via** program, so a rule naming
Python as the process does not match a run started from a shell, a session
or a job -- the alerts read `Terminal via Python`, with *"an existing rule
for any via-process was not applied to Python"*, while those process rules
were already stored. The second rule is for `any` process connecting *via*
that Python -- `any` rather than a list of apps, because my-plex is run from
all of them and enumerating them never ends.

**Every other command refuses root** (err 00001): as root, my-plex's venv,
cache, your config and zsh completion would land in `/var/root` instead of
your home, and nothing it does needs privilege. The runs that only PRINT
work as root, because they touch none of that: a bare `my-plex`, `--help
[WHAT]` (also `--help=WHAT`, `-H`, `-HWHAT`) and `--version`. A help flag
after `--` is a plain argument and asks for no help, and one bundled with
other flags (`-VH`) is refused as root. `--create-config` is refused although
its plain form only prints: `--create-config FILE` writes, and one flag is
not half-allowed. So is `--stamp-version`: it rewrites a file of the checkout
and amends a commit.

#### What it prints

A fresh machine, in a root shell. The site config, `/etc/my-plex.conf`, says
`RUN_AS_USER = 'plexuser'`, `PLEX_DB_REMOTE = 'user@192.0.2.10'` and
`PLEX_API_REMOTE = '192.0.2.10'`:

```
# my-plex --install
 >>> my-plex --install          (root: the firewall half)
    > user:    plexuser        (RUN_AS_USER, site: /etc/my-plex.conf)
    > process: /opt/homebrew/bin/python3
    > (the BASE Python the launcher runs under -- it exists before any
       venv; the rule also covers other scripts this Python runs)
    > and `ssh` for the Plex server: my-plex reads its DB and moves its
      files over ssh, so there the firewall names ssh
    > owner:   plexuser        (whose rule it is -- not root, who writes it)

 >>> two rules per remote: the program itself, and `any` process via it
     (Little Snitch names a run from a shell "Terminal via Python")
   > api.themoviedb.org       [rc 0 0]  TMDB API: original-language backfill, --unmatched --resolve
   > api4.thetvdb.com         [rc 0 0]  TVDB API: episode data for --missing
   > www.fernsehserien.de     [rc 0 0]  episode data for German libraries (scraped; no API key)
   > pypi.org                 [rc 0 0]  pip, building the venv on a first run
   > files.pythonhosted.org   [rc 0 0]  pip again: where the wheels themselves come from
   > 192.0.2.10               [rc 0 0]  the PLEX SERVER's API -- every call, every --update-cache
   > 192.0.2.10               [rc 0 0]  the Plex server over SSH (my-plex) -- every direct DB read and every file operation
 >>> firewall half: 14 rule(s) written, 0 already there (7 remote(s) x 2)
    > a STORED rule is not a MATCHING rule: the proof is the next run
      getting through (my-little-snitch log /opt/homebrew/bin/python3)
 >>> the reencode LaunchDaemon (my-plex.reencode)
    > none: the Plex database is not on this machine (PLEX_DB_PATH) -- it runs on the Plex server
 >>> the TMDB/TVDB API keys for plexuser (API_KEYS_RECORD)
    > none: API_KEYS_RECORD is empty -- each user sets the keys in their own config

 >>> dropping to plexuser for the rest -- nothing below this line runs as root
```

Then, as `plexuser` -- after the venv bootstrap's own lines, with pip's
output, since this machine has no venv yet:

```
 >>> my-plex --install          (as plexuser: the ssh half)
    > the firewall rules: root's half, done before it handed over

 >>> the ssh Host entry my-plex's own ssh goes through
    > alias 'my-plex' -> user@192.0.2.10   (PLEX_DB_REMOTE, site: /etc/my-plex.conf)
 >>> wrote /Users/plexuser/.ssh/my-plex.conf   [new]
 >>> added, at the top of /Users/plexuser/.ssh/config:  Include /Users/plexuser/.ssh/my-plex.conf
    > ssh -G my-plex: user@192.0.2.10 port 22
 >>> one login through it: ssh my-plex true   [rc 0]

 >>> SUMMARY  --install: firewall rules by root's half; ssh Host entry written
```

A second run writes nothing: root's verdict reads `0 rule(s) written, 14
already there`, the ssh half prints the values it compared with `[nothing
written]`, and the summary ends `ssh Host entry unchanged`.

On the Plex server, between `ssh -G` and the login, the host keys follow:

```
    > host key  192.0.2.10 is this machine: 3 key(s) in /etc/ssh, 0 already in /Users/plexuser/.ssh/known_hosts
    > 192.0.2.10 ecdsa-sha2-nistp256          [recorded in /Users/plexuser/.ssh/known_hosts]
    > 192.0.2.10 ssh-ed25519                  [recorded in /Users/plexuser/.ssh/known_hosts]
    > 192.0.2.10 ssh-rsa                      [recorded in /Users/plexuser/.ssh/known_hosts]
```

and the summary names them beside the Host entry, only what that run wrote:
`ssh Host entry written; 3 host keys recorded`, or, the entry already right,
`ssh Host entry unchanged; 1 host key recorded`.

### Requirements
- Python 3.10+ (uses `match/case`): under an older `python3` every command,
  `--help` and `--version` included, ends in one ERROR line naming it
- SSH access to the Plex server (for database and file operations)
- SQLite3 and `python3` on the Plex server
- For moving and renaming, a disk that can refuse a name already taken in the
  step that renames (APFS can): a move never replaces what another program puts
  there meanwhile. On a disk that cannot, a file still moves where the disk has
  hard links; the rest is refused with the disk's error, and nothing is changed

## Quick Start

```bash
# First time: build the cache (reads entire Plex DB, takes ~1 minute)
my-plex --update-cache --force-plex

# List all libraries (with supported status)
my-plex --list

# Show detailed library info
my-plex --libraries

# Search for a title
my-plex --info 'Tagesschau'

# Search by directory name (when Plex title doesn't match)
my-plex --info 'die millionenshow'

# Find duplicates -- all of them, or one item's (compared against every library)
my-plex --duplicates
my-plex Movie:123 --duplicates

# Find broken files
my-plex --broken

# Run all 12 problem checks in one pass
my-plex --problems

# Show full details for each check
my-plex --problems -V

# Run individual checks
my-plex --broken
my-plex --excess-versions 3
my-plex --unmatched
my-plex --unsorted
my-plex --mismatched
my-plex --renumber --plex          # Plex metadata numbering issues
my-plex --reencode
my-plex --renumber
my-plex --problems --tsv

# Scope any check to a specific item
my-plex Series:5191 --problems      # All checks for one series
my-plex Series:5191 --broken        # Broken files for one series
my-plex 'Tagesschau' --unmatched # Check a specific title

# Which files and which Plex entry would go (preview)
my-plex 'Some Movie' --rm --del --try

# How many episodes would be marked (preview)
my-plex 'Some Series' --set-watched --try

# Detect and fix incorrect episode numbering (preview)
my-plex --renumber --fix --try

# Fix numbering for a specific show
my-plex Series:5191 --renumber --fix --try

# Missing episodes for a series
my-plex --missing 'Tagesschau'

# Missing episodes from the episode list on disk: nothing fetched, nothing written
my-plex --offline --missing 'Tagesschau'

# Which episode the broadcast of a day is, for another program (key, date, reserved, season, confirmed)
printf '1/01\t2026-03-02\t-\t-\t-\n' | my-plex --get-episode-infos 'Tagesschau'

# Missing episodes for all shows in a library
my-plex lib6 --missing

# How much of a library its episode lists have, per series and in total
my-plex lib5 --coverage

# The files not in their list, too
my-plex lib5 --coverage -V

# Sort new recordings (preview)
my-plex --sort-new --dry-run                    # shortcut for --unsorted --fix
my-plex --unsorted --fix --dry-run              # equivalent
my-plex 'Tagesschau' --unsorted --fix --try   # sort one series

# Sort movies in a specific library
my-plex lib4 --sort-new --dry-run

# Sync Plex metadata to disk markers
my-plex --plex2disk --dry-run

# Sync disk markers back to Plex
my-plex --disk2plex --dry-run

# Both, then save what only Plex's database knows -- and that alone
my-plex --sync --dry-run
my-plex --plex-save

# On the Plex server, Plex stopped: bring it into a new database (preview)
my-plex --plex-restore --dry-run
```

## Configuration

Configuration files are Python, run with `exec()`. my-plex reads two
layers of them, the later winning for a key both set:

1. **The site config**, the same for every user of a machine: every one of
   `<dir>/my-plex.conf` and `<dir>/my-plex` that exists, where `<dir>` is
   `CONFIG_SEARCH_DIR` from the site file `/LINKS/default/site.conf`, and
   each name's `<name>.GLOBAL` there (my-rollout links both trees' files
   into that directory; the one linked from the `global/` tree is read
   first), else the first of `/etc/my-plex.conf` and
   `/usr/local/etc/my-plex.conf`. Without a site file, only the latter two.
2. **Your config**: `~/.my-plex/my-plex.conf` or `~/.my-plex.conf`. Two
   different files there are an error -- merge them into one.

The `.GLOBAL` name is read in the site's search directory only, nowhere
else. A name that is a link pointing nowhere is skipped, with a warning
naming it; the search goes on with the next name.

Each file runs with every value set before it defined, so yours can extend
a site value (`X = X + [...]`); a plain assignment replaces it whole. The
Plex token and API keys (`PLEX_XML_URL`, `PLEX_TOKEN`, `TVDB_API_KEY`,
`TMDB_API_KEY`) belong in your config only -- or, for the two API keys, in
root's record `API_KEYS_RECORD`, which `--install` copies for you; a key
your config sets wins over the copy -- and the keys of
`--install` -- `PLEX_DB_REMOTE`, `PLEX_DB_REMOTE_IDENTITY`,
`LITTLE_SNITCH_CLI`, `RUN_AS_USER` and `PLEX_API_REMOTE` -- in the site
config only: my-plex refuses them in the other. As root, a config file --
site or named -- is read only when root owns it, and every directory above
it, and neither group nor others can write them: a config is Python, and
root would run another user's code. A config file that cannot be read, fails
to run, or sets a key or a value my-plex refuses stops the run; `--help` and
a bare `my-plex` only warn.

`$MY_PLEX_CONFIG` (a config for ONE run: a test, a CI job, a one-off), else
`--config FILE` / `-C FILE`, names a file that is read **alone** -- by that
run and by every my-plex it starts (a pipeline's phases), which get
`--config` as `$MY_PLEX_CONFIG_INHERITED`, read after their own `--config`:
a phase that names its own config keeps it. Such a path that is not there is an
**error**, never a fallback. A test run (`--run-tests`), and every my-plex
it starts, reads neither the site config nor yours -- only a file a test
names. `my-plex --help config` prints the read order from
the same code that reads.

`my-plex --config` prints the files read, in order, then one line per key
they set, with the layer that set it -- `-DD` names each key's file too:

```
# config files read, in order -- for a key both set, the later wins:
#   site   /LINKS/default/my-plex.conf -> ../global/etc/default/my-plex.conf
#   yours  /Users/you/.my-plex.conf
PLEX_DB_REMOTE             = 'user@192.0.2.10'            (site)
PLEX_XML_URL               = 'http://192.0.2.10:32400/library/sections?X-Plex-Token=<redacted>'   (yours)
TMDB_API_KEY               = <redacted, 32 chars>         (yours)
```

A link shows its own target, as `ls -l` does. A file the search chose but
did not read says why, e.g. `(points nowhere -- skipped)` for a dangling
link. It never prints a secret: a secret-named key shows only its length, and
the token in a URL is cut out, whatever its case.

A key my-plex no longer reads (`DISK_MAP`, `PROBLEM_CATEGORIES_DISABLED`, ...)
stops every run, naming each file that sets it -- a link with its own target,
so a farm entry shows the file behind it -- delete it from all of them.

```python
# Required in the site config: the Plex server as you would ssh to it
PLEX_DB_REMOTE = 'user@192.0.2.10'
# Optional, site config: the key that logs in there, when not a default one
PLEX_DB_REMOTE_IDENTITY = '~/.ssh/keys/plex-server,id_ed25519'
# The ssh alias --install writes from it (the default)
PLEX_DB_REMOTE_HOST = 'my-plex'
# Site config, for --install as root: the user it hands over to (else the
# user who ran sudo), and the Plex server's API address, without the token
RUN_AS_USER = 'plexuser'
PLEX_API_REMOTE = '192.0.2.10:32400'
# Site config: when --reencode --resolve, started by the LaunchDaemon
# --install writes on the Plex server, may start new files (cron's fields);
# the launcher holding Full Disk Access it starts, when the media need one
REENCODE_SCHEDULE = '30 18 * * *'
REENCODE_DURATION = '6h'
REENCODE_LAUNCHER = '/Library/PrivilegedHelperTools/fda-my-plex'
# The command line warnings are mailed through (my-plex appends `warn SUBJECT`)
MAIL_CMD = 'my-mail'

# Site config: the Plex database's path on the server.  No default: a
# command that reads the database stops without it, naming where to set it;
# one that reads only the cache never asks.  The value is an example -- a
# macOS server's standard path, for a server run by plexuser
PLEX_DB_PATH = '/Users/plexuser/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db'

# Optional, site config: the folder on the Plex server --plex-save writes
# into.  Default: the folder that holds every library's folders
PLEX_SAVE_DIR = '/server/path'

# Optional: Alternative mount points (for local file access)
ALTERNATIVE_ROOTPATHS = [('/server/path/', '/local/mount/')]

# Optional: API keys for --missing episode sources
TVDB_API_KEY = 'your-tvdb-key'    # Free: https://thetvdb.com/dashboard
TMDB_API_KEY = 'your-tmdb-token'  # Free: https://www.themoviedb.org/settings/api

# Optional: Per-library episode source override
MISSING_EPISODES_SOURCE = {'lib5': 'fernsehserien.de', 'lib6': 'tvdb'}

# Optional: Episode renumbering filename pattern (for --renumber --fix).
# {{NAME}} is filled in here, in every template and in --format; {NAME} and
# an unknown name are refused, the message naming what to write
RENUMBER_NAME_PATTERN = '{{S0XE0X}} {{TITLE}}'

# Optional: Duplicate detection — ignore cross-library duplicates
DUPLICATES_IGNORE_LIBRARY_COMBINATIONS = [['lib2', 'lib3', 'lib4']]

# Optional: Default filter scope (applied to all listing commands)
DEFAULT_SCOPE = 'watched:no'  # Only show unwatched items by default

# Optional: Unified disk ↔ Plex marker map (drives both --plex2disk and --disk2plex).
# One entry per Plex variable; each entry has scope, merge policy, and a
# `values` map of Plex-value → marker template + recognising regexes.
DISK_PLEX_MAP = {
    'AUDIO_LANG': {
        'scope': 'file',
        'merge': 'disk',  # filename is ground truth
        'values': {
            'de':      {'plex2disk': '[de]',
                        'disk2plex': [r'\[(de|german)\]', r'_TVOON_DE\.']},
            'fr':      {'plex2disk': '[fr]',
                        'disk2plex': [r'\[(fr|french)\]']},
            'en':      {'plex2disk': '[en]',
                        'disk2plex': [r'\[(en|english)\]']},
            'unknown': {},  # mute placeholder bucket
        },
    },
    'WATCHED': {
        'scope': ['file', 'movie_dir', 'series_dir', 'season_dir'],
        'merge': 'newer',  # most recent timestamp wins
        'values': {
            True: {
                'plex2disk': '[vu@{{WATCHED_DATE}}]',
                'disk2plex': [r'\[vu@(?P<WATCHED_DATE>\d{4}-\d{2}-\d{2})\]',
                              r'\[vu\]'],
            },
        },
    },
}
```

Use `my-plex --help <topic>` for detailed help on any command.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                    my-plex CLI                        │
├──────────┬───────────┬───────────────────────────────┤
│  Cache   │  Plex DB  │          Plex API             │
│ (pickle) │ (SQLite)  │         (plexapi)             │
│          │           │                               │
│ --list   │ --update  │ --scan (lib.update)           │
│ --info   │   -cache  │ --rm (media.delete)           │
│ --broken │           │ --resolve (labels, ratings)   │
│ --missing│           │ --playlist (CRUD)             │
│ --plex2d.│           │ --disk2plex (push)            │
│ (offline)│ (via SSH) │ (HTTP API)                    │
└──────────┴───────────┴───────────────────────────────┘
```

## Testing

```bash
# Run the whole suite
my-plex --run-tests

# Run one scope
my-plex --run-tests disk-map
my-plex --run-tests commands
my-plex --run-tests duplicates

# Run the tests whose title matches -- what a change touches, in seconds
my-plex --run-tests TestRename.test_siblings

# unittest's own output
my-plex --unittest -v

# The tests that really FETCH
my-plex --run-tests TestTsvScrapersE2E
```

**Seven scraper tests reach the network**, in every run: they fetch
api.themoviedb.org and www.fernsehserien.de for real (the TMDB ones skip
without a `TMDB_API_KEY` in your config). A site that does not answer skips
its tests, and the skip names why; one that answers without the episodes fails
them. Behind an interactive firewall an unapproved connection does not fail —
it **hangs** — so run `--install` first on a machine with one: the rules it
writes name exactly these hosts.

**Its temp files live in one private directory**, removed when the run ends,
under the first of `$TMPDIR`, macOS's per-user temp dir and
`$XDG_RUNTIME_DIR` that only root or the user running the suite can write
and where creating it succeeds:
the as-root tests write configs there, and as root my-plex runs no config on
a path another user could change -- `/tmp` included, which is where a run
without `TMPDIR` (as under `my-rollout go`) would otherwise put them. When no
candidate is both private and writable (for instance inside a sandbox), the
run stops with an `ERROR` naming the `TMPDIR` it needs instead of crashing.

A FILTER is a scope name if one matches, otherwise part of a test title; a
FILTER that matches neither prints the scopes with their test counts. Exit 0
when every test passed, 1 otherwise.

It reports **TAP-style** -- the plan `1..N` first, then `ok K - title` /
`not ok K - title` per test as it ends, flushed, so a reader can draw progress
from the stream. `my-rollout go` reads exactly this: a pending copy whose
`--help` names `--run-tests` has its own suite run before the copy is offered,
so a copy that fails its tests is never promoted.

**my-rollout's commit gate runs the tests a change needs**, not the suite
(my-rollout's README, "A tool adopts the commit gate"). It asks my-plex two
things:

```bash
my-plex --run-tests --list          # '<title> TAB <its function>' per test; runs nothing
my-plex --run-tests --titles FILE   # exactly the titles FILE lists, one per line
```

`--titles` runs each title once, in FILE's order, as TAP with the plan their
count; a title no test has is said in a line and fails the run, and an empty
FILE gives `1..0`, exit 0. The tests that read the source only -- the run
list's guard (`TestSuiteRunList`), the err() codes (`TestErrCodes`) and
pyright (`TestTypeCheck`, about 20 s) -- are titled `the suite: Class.method`,
so every gated run includes them. `my-plex.tests.links`, beside the launcher,
ties a test to a definition it does not name -- the launcher, and the
`--run-tests` dispatch the tests reach only by running my-plex. Committing it
put this folder under the gate: a commit of it needs a passing `my-rollout
gate` of its bytes first.

The suite lives in `my-plex_tests.py` and is loaded only by `--run-tests` /
`--unittest` -- never at import time, which is what once killed every command
on a deployed copy. It is looked for beside the modules: a checkout holds the
launcher, the modules and the suite side by side, and a deployed copy is
`bin/my-plex` with `my_plex_boot.py`, `my_plex.py`, `my-plex_tests.py` and
`my_term.py` in `lib/my-plex/` -- one request in `.my-rollout.local`, `++my-plex +
my_plex_boot.py my_plex.py my-plex_tests.py my_term.py`, deploys them as one copy. The tool
tells the suite where the launcher and the modules are as it loads it, because
the tests run the one and read the others.

### Type checking

```bash
pyright --pythonpath ~/.python.venv/my-plex/bin/python3
```

`pyrightconfig.json` configures it.  The interpreter matters: my-plex runs
inside its own venv, and without it pyright cannot resolve `plexapi` and
reports that import as an error.

The mode is strict.  `my-plex --run-tests typecheck` fails on any finding in
`my_plex_boot.py`, `my_plex.py` or `my-plex_tests.py`, and is skipped when
pyright is not installed.  A rule a file turns off is turned off in that
file's header, with its reason.

## Version and release

```bash
my-plex --version              # v4 (commit a16da3b, build 1a2b3c4d5e6f)
my-plex --stamp-version        # analyze: what would be stamped
my-plex --stamp-version go     # record HEAD in SCRIPT_COMMIT, amend HEAD
```

- A release is a number: `my-rollout release py/my-plex` sets `SCRIPT_VERSION`
  and stamps `SCRIPT_COMMIT`, the commit the release builds on, in one commit.
  `--version` names that pair; a tag is the user's and changes nothing in it.
- A checkout whose git holds `SCRIPT_COMMIT` counts the commits to the tool's
  files past the release: `v4+3 (commit a16da3b, 3 commit(s) past the v4
  release, unreleased, build ...)`. A copy anywhere else is the release it names.
  A change of my-term's `my_term.py` is no commit of my-plex's: it changes the
  build id alone.
- The **build id** is a hash of the launcher `my-plex`, `my_plex_boot.py`,
  `my_plex.py` and `my_term.py` together, so two installs that differ in any of them never
  report the same `--version`; compare installs by diffing it.
- `--stamp-version go` re-stamps `SCRIPT_COMMIT` alone by amending HEAD, so its
  sha lags HEAD by one. It refuses a commit that is already pushed, a HEAD
  that touches none of those files, anything staged, or uncommitted edits
  to any of them.

## Learned

### 2027-01-02 20:45  #FROM:Epson's user's guides and data sheets for the projectors EH-LS800W and EF-62N (PDF; the EF-62N's guide is the one of the EF-72/71/62/61)

- EH-LS800W: Android TV with Google Play, HDR10 and HLG. EF-62N: Google TV, HDR10, Dolby Audio. No document states the Android version; the projector shows it in its settings, and an update may change it.
- EH-LS800W: what an app on its own Android TV plays leaves the HDMI (ARC) port as stereo ("2 ch (PCM)"); 5.1 sound (AC-3, DTS) passes only from a device on its HDMI input. So surround sound there needs a box of its own, whichever player is chosen.
- EF-62N: its one HDMI port does ARC and eARC; its guide names no such limit and leaves the formats to a separate Epson document.

### 2027-01-02 20:38  #FROM:https://rayplayer.com/en

- Ray (by TechSpecs) is a media player whose point is subtitles: it generates, translates and dubs them by AI. Playing is free; the AI costs money, on the computer itself (Ray Local) or on Ray's servers (Ray Cloud).
- Apps for Windows, macOS, Linux, iOS and Android. Android TV stands in the page's list of platforms, but so do consoles its FAQ calls "on the roadmap", and the FAQ says TV processors are too weak for Ray's work: an app for Android TV is not proven.
- It goes beside a server, in two ways: Plex, Jellyfin and Emby tell Ray's servers of each new file by a webhook, and subtitles are generated there; in Kodi and Stremio a Ray add-on notices what plays and "sends the media to our server".
- What it makes is a standard SRT file, which any player shows.
- The page names no add-ons for Ray's own screen. Its API sells the subtitle, dubbing and picture work, not a way into the player.

### 2027-01-02 20:25  #FROM:the Plex database (`devices`, `media_items`, `media_streams`; Plex Media Server v1.43.6.11212-fa660d0cd), read only

- A replacement player hardly needs 4K or HDR for this library: 9 of 42,274 files are 3000 pixels wide or more, 6 video streams are marked HDR.
- The sound is mostly AAC and MP3; AC3, E-AC3 and DTS (`dca`) are in over 1,300 files, AV1 video in about 60.
- `devices` names each player by the name it gives itself and its platform (`Android`, `iOS`, `macos`), never its model.

### 2027-01-02 20:12  #FROM:https://github.com/croneter/PlexKodiConnect (README, branch python3-beta)

- PlexKodiConnect is an add-on that puts Kodi in front of a Plex server: it copies the server's library into Kodi's own database, so "virtually any other Kodi add-on" and any skin work on it.
- It supports Kodi 19, 20 and 21; 22 (alpha) only in a first form. It plays by direct path (`\\server\...`) or through Plex, and syncs playlists both ways.
- It asks that Plex alone manages the videos: what stood in Kodi's database before may be lost.
- The add-on holds `context_menu.py` and `service.py`: a menu entry on an item and a process in the background are both ways in for code of one's own.

### 2027-01-02 20:12  #FROM:https://jellyfin.org/docs/general/server/plugins/ and https://jellyfin.org/downloads/clients/

- Jellyfin's plugins run in its SERVER (a template repository starts one; kinds: metadata, notifications, channels, sign-in, live TV, general). The page names none that adds a button to a player's screen.
- Official apps: Android TV and Fire TV, iOS and iPadOS, macOS ("Jellyfin Media Player"), and JellyCon, an add-on for Kodi.

### 2027-01-02 20:12  #FROM:https://emby.media/download.html

- Emby's server runs on macOS; its apps on Android TV, iOS, macOS, the web, and in Kodi. The page says nothing of extensions.

### 2027-01-02 20:12  #FROM:https://firecore.com/infuse

- Infuse runs on Apple's devices only (iPadOS 18, macOS 15, tvOS 18.5 or newer), so not on Android TV.
- It plays from a Plex, Emby or Jellyfin server and keeps "watched history and ratings in sync". The page names no add-ons.

### 2027-01-02 20:12  #FROM:https://kodi.tv/download/, https://kodi.wiki/view/Add-on_development, https://kodi.wiki/view/HOW-TO:Install_Kodi_for_iOS, https://html.duckduckgo.com/html/?q=rayplayer

- None was read: Kodi's two sites refuse a program (403), the search engine asks for a human. So Kodi's devices and add-ons are not known from these.

### 2026-12-30 00:20  #FROM:the Plex database (a copy of 2026-12-27; Plex Media Server v1.43.6.11212-fa660d0cd)

- Only Plex's own `Plex SQLite` can write `metadata_items`: its collation and full-text triggers are not in the system's `sqlite3`.
- `metadata_items.hash` is the SHA-1 of the guid, and names the bundle on disk: `Metadata/<TYPE>/<hash[0]>/<hash[1:]>.bundle`. An uploaded image lies in its `Uploads/`, a season's and an episode's in the bundle of the series.
- `local://<N>` and `tv.plex.agents.none://<N>` hold the database's own number: in a new database the same guid is another item.
- What is watched hangs on the guid (`metadata_item_settings`, `metadata_item_views`), so it outlives the item: 21 begun and 44 watched ones had no item any more.
- A collection's members are `taggings` of a tag whose number is the collection's `index`. A playlist names the libraries it draws on by number (`pv:sectionIDs`).
- Downloaded subtitles are in the second database, `com.plexapp.plugins.library.blobs.db` (`blob_type` 3). Some text in the first is no valid UTF-8.

### 2026-12-29 10:57  #FROM:the codec names in the Plex library, as `--update-cache` read them

- H.265 video is `hevc` (1855 films and episodes), H.264 is `h264` (11,511): never `h265` or `avc`. `codec:` takes those names too and looks for Plex's.

### 2027-01-02 03:05  #FROM:https://www.fernsehserien.de/suche/<query> and 12 series pages and their `/episodenguide/` pages

- Search lives at `/suche/<URL-encoded query>` (each result is `<li class="... suchergebnisse-sendung"><a ... href="/<slug>">`). `/suche?q=<query>` renders the empty search form with no results.
- Some documentary series have only `/episodenguide/0/<id>` guides (main list, Specials, short formats) whose `itemprop="episode"` entries carry no `itemprop="episodeNumber"` and whose `/folgen/<slug>-<id>` URLs begin with the title itself (e.g. a year like `2057-...`), not an episode number. Only `/folgen/<S>x<E>-` or `/folgen/<N>-` with title `Folge <N>` carries a real episode number.
- A show with several seasonal guides (e.g. a 3-season regional run before a 12-season national run) lists both `/episodenguide/staffel-<N>/<id>` blocks on `/<slug>`; a seasonless show can list both a shorter original cut and a longer revised cut under `/episodenguide/0/<id>` with `<N> Folgen` in the link text.
- Some series pages have `/sendetermine` only and neither `/episodenguide` nor `/folgen/` links (0 episodes).

### 2026-12-27 12:00  #FROM:https://developer.plex.tv/pms/ (API 1.2.5, "Supported in PMS >= 1.43.6")

- What is playing now can be asked: `GET /status/sessions`; `/:/eventsource/notifications` and `/:/websocket/notifications` stream the server's events.
- What can be changed: `PUT /:/rate` (0 to 10 on an item), `PUT /library/metadata/{ids}` (title, sort title); playlists can be created. All of it needs a user's token.
- It says nothing of extensions inside Plex's own apps, so whether there are any is not known. https://support.plex.tv refuses automated reading (403) and was not read.

So a page of one's own can show the episode now playing and take a word about it; a button inside Plex's apps is unproven.

### 2026-12-27 12:59  #FROM:https://www.fernsehserien.de/<SHOW>, .../<SHOW>/episodenguide and .../<SHOW>/episodenguide/0/<ID> (one show with 28 seasons and Specials)

- A show's Specials are a guide of their own, at `/<SHOW>/episodenguide/0/<ID>` with another ID than the seasons', its pages `/2`, `/3`, ... beside it; `/0/<ID of the seasons>` is no page.
- Only `/<SHOW>` links it, by the text `Specials`. `/<SHOW>/episodenguide` lists the Specials below the seasons and names no ID for them.
- Its episodes are numbered from 1 and marked up as those of a season.

### 2026-12-27 11:40  #FROM:Plex Media Server.log and the Plex database (`metadata_item_settings`; Plex Media Server v1.43.6.11212-fa660d0cd), read only, a `--renumber --fix` of five episodes in a row

- The scan logs `Migrating metadata settings from <GUID> -> <GUID>` for each file that goes to another number: the row of the item it leaves becomes the row of the item it goes to. Five such lines in one second carried the first episode's play count and date over four unwatched ones to the last.
- Not seen, so not known: whether it does so when the item it leaves keeps another file, and whether it writes over what the item it goes to has. The tests' stand-in for Plex does both.
- my-plex's cache holds no `guid` for an episode (0 of 14,857), so none can be compared.

So after a rename the state of every episode concerned is set from what it was before, and Plex's is not trusted.

### 2026-12-27 10:05  #FROM:ffmpeg 9.1 (`ffmpeg -c copy` of 9 `.avi` and 2 `.mpg` files into `.mkv`, read only on the originals)

- An `.avi` with B-frames has video packets without a display time (`pts`), an `.mpg` has some too: the copy ends with `Can't write packet with unknown timestamp`, exit code 234, whatever the sound is.
- `-fflags +genpts` before `-i` works the times out. Over the first 2 minutes the copies showed the same pictures and sound as the originals, 40 ms apart but for up to three pictures in two of the files; files that copied without it came out the same.
- mp2 sound and MPEG-1 video copy into Matroska. One `.mpg` whose own times jump lost 17 of its 184128 video packets.

### 2026-12-27 10:05  #FROM:the codec names in the Plex library, as `--update-cache` read them

- Plex writes `mpeg1video` for MPEG-1 video and `dca` for DTS sound, never `mpeg1` or `dts`. That it writes `mpeg2video` for MPEG-2 is inferred from these: no file here has it.

### 2026-12-26 10:18  #FROM:the Plex Media Server logs of 2026-12-25 and 26 (`Plex Media Server*.log`; v1.43.6.11212-fa660d0cd)

- A detection started for a new file, at any hour, logs `[LongRunningJobManager/CreditsDetector] Scheduling job for item <ID>`; one of the nightly maintenance logs `Butler: Scheduling credits marker creation for`. Most items of a night are skipped as `Already up to date`.
- A credits detection that yields nothing counts as failed and is tried again the next night; after the 4th failure Plex logs `has failed too many times, we will not retry again`. Of the 294 detections of both nights 3 succeeded; those looked at took 14 to 30 s each. That the videos have no credits Plex can find is inferred: the scanner's log names no error.

### 2026-12-26 10:18  #FROM:plexapi 4.18.3 (`plexapi/settings.py`, `plexapi/server.py`)

- `PlexServer.settings` is read once and kept: a change is only seen by asking `server.query('/:/prefs')` again.
- `Setting.set()` knows the types `bool`, `double`, `int` and `text`; one of type `enum` raises KeyError.

### 2026-12-25 10:34  #FROM:https://www.fernsehserien.de/quarks

- One address can hold several series, each with a guide under its own number: the page `quarks` links
  `episodenguide/0/37681` (the show itself, "bisher 751 Folgen", since 1993), then `40101` (Quarks XL), `48967`
  (Quarks im Ersten, 275 episodes since 2016) and `45994` (Quarks extra). The show's own comes first.
- The page of such a guide names both in its title: "Quarks Quarks im Ersten Episodenguide".

### 2026-12-25 09:35  #FROM:https://www.fernsehserien.de/<SHOW>/episodenguide/staffel-<N>/<ID> (10 pages of 6 shows) and .../<SHOW>/sendetermine/-<N> (14 pages of one show)

- An episode can have several first days, each an `<ea-angabe data-sort="0-<DAY>">` (`1-` for the original) whose `<ea-angabe-titel>` says which: `Deutsche TV-Premiere`, `Deutsche Free-TV-Premiere`, `Deutsche Streaming-Premiere`, `Original-TV-Premiere`. Of 21 episodes with both, 2 had them on one day; the streaming one came 1 to 3 days before the TV one for 13, and 333 days before it for 6.
- Every page of a guide with `staffel-<N>` links names all seasons, and an old show can have season 1 (one episode) and then nothing before season 14. Guides without them (`/episodenguide/<N>/<ID>`) link the season itself and the one before.
- An address may be sent on to a newer one of the same show (`<SHOW>` to `<SHOW>-d`); the links on the page name the newer.
- The broadcast pages hold 120 broadcasts each and go back to a show's first years. They name season and episode only where the guide has the episode: before that, a day and a title and no link.

### 2026-12-24 09:45  #FROM:the Plex database (`metadata_item_views`, `metadata_item_settings`; Plex Media Server v1.43.6.11212-fa660d0cd), read only

- A mark is a row of `metadata_item_views` with `view_type` 1, a play one with `view_type` 0.
- Marking a series watched marks every episode of it: 278 episodes in 12 seasons hold a mark and the same `last_viewed_at` of one second, where marks made one by one ran at 22 to 39 a second (that the group was ONE request is inferred: the server's logs no longer reach back to it).
- It does so to the episodes already watched too: their `view_count` went up by 1 and their `last_viewed_at`, months of different dates, became that one second.
- The season's and series' own rows kept their `last_viewed_at` and `view_count`, so a date written into a folder's own row reaches none of its episodes.

So `--disk2plex` and `--set-watched` mark a season or series as its episodes, only those Plex has not watched yet.

### 2026-12-21 13:30  #FROM:Little Snitch's alert for a `--reencode` launchd job (a screenshot), and `my-little-snitch` 1.13's `list` and `log` of the same night

- The job's connection to the Plex server's bare IP was shown as `Python` alone -- not as `<FDA helper> via Python` -- and held behind the alert from 02:00 until the user saw it, with `For security reasons, an existing rule for any process was not applied ... The process has no code signature` (Homebrew's `Python.app` is ad-hoc signed).
- Its `Hostname could not be determined`, though the `*.plex.direct` name of that IP was among the names Little Snitch listed as known for it: a DOMAIN rule (`plex.direct`) does not match a connection made to the bare IP.
- Held connections show in `log` as `out <n> B, in 0 B` with no `1 connect`; none of them is counted as denied.

So a run must connect by the name its rule names (see "Where each rule's remote comes from" under Installation); the `WARNING` from `_plex_rule_gap` says when `PLEX_URL` does not.

### 2026-12-13 11:05  #FROM:Plex Media Server.log (Plex Media Server v1.43.6.11212-fa660d0cd, a night of `--reencode --resolve`)

- Each new file Plex scans in a series gets an intro detection job (`Scheduling an intro detection job for <show> S<n>`) and a credits detection job: one short-lived `Plex Transcoder` each, a new PID every time, minutes apart -- 27 encodes in one night gave 27 intro detection jobs.
- Such a job's arguments name an output under `.../Transcode/Detection/<uuid>` (`-f flac`, `-f null`) and a `-progressurl .../video/:/transcode/session/<uuid>/<uuid>/progress`; it runs in a `Transcode/Sessions/plex-transcode-*` directory, which is not in its arguments.
- Butler's loudness analysis (`LoudnessJobManager`) runs `-af loudnorm ... -f null -` with a `-progressurl .../video/:/transcode/session/job/...`.

So a reencode that waited on every `Plex Transcoder` waited on the detection jobs its own encodes caused, all night; `_is_plex_background_transcode` tells them from a stream by these arguments.

### 2026-11-30 13:28  #FROM:plexapi 4.18.3 (my-plex's venv, plexapi/base.py, plexapi/mixins/rating.py, plexapi/mixins/played_unplayed.py, plexapi/media.py)

- `updateProgress(time, state='stopped')` sets a video's progress in milliseconds; 0 does not work (`markPlayed` / `markUnplayed` instead).
- `rate(rating=None)` sets the user rating, 0 to 10; no argument clears it.
- A Plex object has no `save()`; attribute writes stay local. `edit()` / `saveEdits()` send edits.
- No call sets `lastViewedAt`: `markPlayed()` scrobbles with no date.
- A `Media` (one version of an item) has `delete()` (that version only) but no `title`, `rate()`, `updateProgress()` or `markWatched()`: those are the item's.

## Contributing

Open Source — contributions are welcome.

## License

GPL-3.0-or-later (copyleft) -- see [LICENSE](LICENSE). Derivative works must be
released under a compatible license.
