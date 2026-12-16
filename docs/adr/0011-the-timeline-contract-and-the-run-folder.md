---
status: accepted
date: 2026-12-07
---

# The timeline contract and the run folder

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser writes three outputs of its own for one
examined host: the timeline, the accounts output and the overview,
with two noise files beside them holding what its noise rules dropped.
Their columns, formats and file names are what an analyst, and any
program reading them, relies on from one release to the next.

Two kinds of reader open them. Experienced incident responders come
first, in this order: Timeline Explorer with a plugin and layout made
for these files, LibreOffice Calc with ODS, Timeline Explorer with the
CSV alone, Calc with the CSV. Agents that run the analyser at an
incident's outset and start from its results come second.

In the project's tests of Timeline Explorer 2026.11.0 and LibreOffice
Calc 26.8.3, on Windows 11:

- Timeline Explorer's grid showed one line per row in every form
  tested; its details pane showed CR LF and LF inside a value as lines,
  and its search and filter matched across them; a lone CR was lost in
  every view tried.
- Timeline Explorer opened neither a JSON document (`.json`) nor a
  JSON Lines file (`.jsonl`) as JSON: its generic plugin split both as
  delimited text.
- A Timeline Explorer plugin of the project's own, unsigned, loaded
  and matched its header; it typed a time column (date filter, sort by
  instant), loaded a "not determined" token as an empty cell, and its
  default layout carried whole-row colour rules. A layout rule named
  `Format0` clashed with an analyst's global rule of the same name on
  a column the file had, and the file did not load; Timeline Explorer
  names the rules it makes `Format0`, `Format1` and so on.
- Calc showed every line of an ODS cell at optimal row height; a tab
  in an ODS cell copied out of Calc as U+0001. Its CSV import, with
  the character set left at Automatic, read UTF-8 without a byte order
  mark as ISO-8859-1.
- In LibreOffice Calc 26.8.3.1, run headless on Linux (amended
  2026-12-12): a sheet holds at most 1,048,576 rows, and rows past
  that were dropped on load without a message; a date-time cell keeps
  about six fraction digits of a second at today's dates and shows at
  most five, rounded; a cell of 99,005 characters was kept whole,
  though Calc shows at most 32,767 characters of a cell; a row is at
  most 115.596 cm high, about 255 lines at the default font; a sheet
  at the row limit, each row two lines, loaded and exported in 63.0 s
  with row heights left to Calc and 18.4 s with heights written in the
  file.

An examiner will ask:

- what each column holds, and how a row's source can be found again;
- how times are written, and which times were converted;
- what a line break inside a cell does in each reader;
- what a colour on the timeline means, and where it is shown;
- which files a run writes, under which names, and in which formats;
- what may change between releases without notice.

## Considered Options

The timeline's columns:

- The analyser's own fourteen columns, Source last.
- l2tcsv's or ForensicTimeliner's header, which Timeline Explorer's
  built-in plugins type and colour.

Source:

- The artefact and, for each record, its place in the kept native
  output (file and line, row or item).
- The artefact and the record's own identity in it (an event record
  number, an MFT entry, a key and value name).
- The artefacts as one analyst names them to another, with no record
  locator.

A line break inside a cell:

- No breaks: values joined on one line, a break shown as a control
  picture.
- Real breaks, inside Details only.

A form for agents:

- CSV only.
- JSON Lines beside the CSVs on every run.
- JSON Lines when asked for, with a choice to leave the CSVs out.

ODS:

- One workbook holding every output.
- One file per output.
- Two workbooks: the outputs an analyst reads, and the noise files.

An ODS sheet with more rows than Calc opens (amended 2026-12-12):

- Further sheets in the same workbook.
- The output's rows in the CSV only.
- The ODS form refused for that output.

Times in ODS (amended 2026-12-12):

- Text, as in the CSV.
- Date-time cells, cut to what Calc shows exactly.

ODS row heights (amended 2026-12-12):

- Optimal, every line of Details shown.
- Written by the analyser, as many lines as Details has up to four.

A time stated in a zone other than UTC:

- Converted to UTC, the basis named.
- Placed unconverted, without a trailing `Z`.

The examined host's name:

- In the run folder's name and the file names.
- In the file names only.
- Neither.

A byte order mark on the CSVs:

- None.
- One, so that spreadsheets read UTF-8 when the file is opened
  directly.

Colour:

- None.
- Whole rows, by tactic or by criticality.
- Cells, each coloured column with colours of its own: Tactics by
  tactic, Criticality by level.

The tactic that colours a Tactics cell, where a row has several:

- The first in ATT&CK's matrix order.
- One fixed for each kind of action.
- The tactic the row's strongest technique serves in that action.

An action that crosses hosts, in `Host`:

- The examined host alone, the other host in Details.
- Source and destination, each by its host name alone.
- Source and destination, each by every name and address its records
  give.

A side of such an action that its records do not name:

- `not determined (<reason>)` in its place.
- `?` in its place, the reason in Caveats.

## Decision Outcome

Chosen options: the analyser's own columns; Source as artefacts an
analyst names, with record locators in the JSON Lines form only; real
line breaks in Details only; JSON Lines when asked for, with the CSVs
optional; two ODS workbooks; times converted; the host in the file
names only; no byte order mark; colour on the Tactics and Criticality
cells, the tactic the action serves; an action that crosses hosts as
source and destination, each side by every name and address its
records give, a side they do not name as `?` with its reason in
Caveats (amended 2026-12-08); in ODS, further sheets past Calc's row
limit, times as date-time cells, and rows of up to four lines
(amended 2026-12-12). Because the timeline is read
first in Timeline Explorer, where the grid shows a row's first line
and the details pane is where a long value is read; because Source is a
quick reference an analyst reads in passing, as a report would cite it,
not a record locator; because a JSON form costs the analyst nothing only
when it is not written for a run no agent reads; because the noise is
kept for checking, not read by default, and a large noise sheet would
slow the opening of the results; because a time placed unconverted
cannot be sorted with the rest; because an analyst may combine the
outputs of runs on several hosts in one folder; and because every
CSV the analyser writes is read by programs as well as people, and
common CSV readers that are not told of a byte order mark take it into
the first column's name (Python's `csv` module on a file opened as
plain UTF-8; Node's csv-parse with its default settings). Colour goes
on cells, not rows, so that each column keeps colours of its own and
tactic and criticality show at once; it follows the tactic the action
serves, because MITRE defines no main tactic for a technique (it lists
a technique under each tactic it can serve), and the same technique
can serve one tactic in one action and another in the next. Neither
MITRE nor any rule engine, timeline viewer or security platform
examined defines colours for tactics. A crossing names both sides
because an analyst follows it to the other host and filters on that
host's name or address, either of which a case's indicators may carry;
values are written as the records give them, since a lookup made at
analysis time says what a name resolves to then, not when the action
happened. An unnamed side is a mark rather than the full token because
`Host` is a narrow column read at a glance, and the reason is kept on
the row (amended 2026-12-08). In ODS, rows past Calc's limit go on in
further sheets because Calc drops them silently and every row must
stay in the form the analyst chose; times are date-time cells so that
Calc filters and compares them as times, cut to five digits so that
what it shows is the CSV's value less its last two digits, never a
rounded one; and rows are at most four lines high so that the sheet
scrolls as a table, the full value staying in the cell for search,
filter and copy, and because Calc otherwise works out every row's
height each time the file opens. The noise workbook is kept for
searching, not reading, so it takes no time on row heights or colour
(amended 2026-12-12).

- **Columns**, in order: `Time (UTC)`, `Time (host local)`,
  `Criticality`, `Host`, `Account`, `Attribution`, `Tactics`,
  `Descriptor`, `Details`, `Techniques`, `Indicator match`, `Caveats`,
  `Time label`, `Source` (amended 2026-12-16: `Criticality` and
  `Indicator match` were `Priority` and `Known-bad`, the knowledge
  base's words taking their place). There is
  no row ID: the order is fixed, and Timeline Explorer numbers its
  lines. `Time (host local)` comes from the host's zone setting, `not
  determined (...)` where the UTC time or the zone is not known. `Host`
  names the examined host, or the source and destination where an action
  crosses hosts. `Account` names the accounts that acted, joined by `;
  `; an account acted on goes in Details. `Attribution` is `definitive`,
  `active window (W12; W15)` naming the accounts output's active
  windows, or `not determined (...)`. `Tactics` and `Techniques` give
  each ID with its name, techniques strongest first; Tactics gives
  first the tactic the row's strongest technique serves in its action,
  then the row's other tactics in ATT&CK's matrix order. `Indicator
  match` names the indicator, or `case indicator: <value>`, and is
  empty where
  none matched.
- **Host, where an action crosses hosts** (amended 2026-12-08): the
  source, ` > `, then the destination, the source first whichever side
  is the examined host (with DC01 examined, a logon to it:
  `WKS01, wks01.corp.example (10.0.0.5) > DC01`; a connection from it:
  `DC01 > FS02`). The examined host is written as the host facts give
  it, with no mark. Each other side gives every host name its row's
  values hold for it, then every address in brackets, comma-joined,
  each as the records give it, with no name lookup; values are put
  together on one side only where the knowledge base says they name the
  same machine, every distinct value kept and only a repeated one
  written once; ports go in Details. A side its records do not name is
  `?`, and the row's Caveats say which side and why; a placeholder
  value such as `-` is taken as naming nothing only where the knowledge
  base says it means that. Where the value a record gives for the other
  side is one the knowledge base says names the examined host itself
  (such as a loopback address), the action does not cross hosts: `Host`
  names the examined host alone, and the value goes in Details. An
  action touching more than two hosts names its source and destination
  here and the others in Details. Details keeps every value that names a
  host under its own label, as its record gives it.
- **Source** lists each distinct artefact a row rests on once,
  foundational first, joined by `; `: the file by its name where that
  name is unique in the input and the file sits where that artefact
  normally lives, else by its source path; a file with no source path (a
  loose file, a collection entry with no manifest row) by its name
  alone, since where it came from is not known; with, in brackets, the
  event ID, table or key its records come from where the file holds more
  than one (`Security.evtx [4624]`). Where each record sits in the kept
  tool output is given in the JSON Lines form, never in the CSV.
- **Formats.** CSV in UTF-8 without a byte order mark, CRLF, every cell
  quoted, the header too. Criticality's values start with one digit
  and a space, so that an ascending text sort puts "not stated" after
  the stated levels. A recovered event log record's caveat is `record:
  recovered (<how, as the tool reports it>)`. The run log and the
  overview give the script as `noctuary <version> (SHA-256 <hex>)`. UTC
  as `yyyy-MM-ddTHH:mm:ss.fffffffZ` on every row, one width so that a
  text sort is a time sort; a time of unknown zone in the same form,
  unconverted, without `Z`; host local time with its offset. A time
  stated in host local time or the analysis machine's is converted to
  UTC by that zone's rules for the time's own date, as the knowledge
  base states they are read, and `Time (host local)` from UTC the same
  way, never by the bias in force when the host was collected; its
  caveat names what the conversion rested on, the value as written kept
  in Details under its time label; a time in an hour a clock change
  repeats or skips says so (amended 2026-12-16: the method was not
  named). Rows are sorted by row time, then
  Source, then Details, as text, so that two runs over the same input
  write the same order. A row's time is the action's time where a field
  of its record holds it, else the record's own time, and the date
  window compares that same time.
- **Line breaks.** Only Details holds them, written CR LF; every other
  cell is one line, its values joined by `; `, and the Descriptor says
  what happened on that line. Details gives values of one line first, as
  `Label: value`, the most telling first, since the grid shows only the
  first line; then each value of several lines, those under five lines
  before longer ones, as `Label:` on a line of its own followed by the
  value's lines as written, with a blank line before the next such
  value; within each of the two groups, the most telling first. In the
  CSV and ODS, a lone CR, and any other control character below U+0020
  bar tab and LF, is written as its control picture (U+2400 plus its
  code); the JSON Lines form keeps the exact value, as does the native
  output.
- **What a run writes.** The timeline, the noise file, the accounts
  output, the accounts noise file and the overview, each in up to three
  formats. A run with no rows writes each output with rows as its header
  alone (an empty file in JSON Lines), and the console and the overview
  say there were none:
  - CSV, always, unless `-NoCsv` is given (placeholder name). `-NoCsv`
    without another format is a refusal (ADR 0003). None of the three
    switches by itself makes a run unprompted.
  - JSON Lines with `-JsonLines` (placeholder name): one object per row,
    keyed by the column names, the same values and tokens as the CSV bar
    control pictures and the ODS's four spaces (it keeps the exact
    value), several values as arrays, `Host` as an array of sides (one
    for a row on the examined host alone, source then destination for
    a crossing, each as the CSV writes it; amended 2026-12-08), Details
    as an ordered list of label and value, and `Records`, each source
    record's place in the tool output (its file relative to the run
    folder, and its line, row or item).
  - ODS with `-Ods`: `<host>_noctuary.ods`, sheets Overview, Timeline
    and Accounts; `<host>_noise.ods`, sheets Noise and Accounts noise.
    Each line of Details is its own paragraph, and a tab written as
    four spaces (amended 2026-12-12 from here):
    - Cells: `Time (UTC)` and the accounts output's Start and End are
      date-time cells, written cut to five fraction digits with no
      zone, shown as `YYYY-MM-DD"T"HH:MM:SS.00000"Z"`; a "not
      determined" token or a time of unknown zone in those columns
      stays text. The overview's Count is a number. Every other cell
      is text, and no cell is a formula or a link.
    - Rows: on the Overview, Timeline and Accounts sheets, a row is as
      high as its Details' lines, wrapped at the column's width, up to
      four lines, its height written in the file; the full value is in
      the cell. The Noise and Accounts noise sheets have one-line rows
      and no wrap. Where a Details passes 32,767 characters, which
      Calc does not show whole, the overview counts such rows and the
      run log lists each by its time and Source.
    - A sheet whose rows pass Calc's 1,048,576, header included, goes
      on in further sheets in the same workbook (`Timeline (2)`,
      `Noise (2)`), in order, each with the header; the run log and
      the overview name each.
    - Every sheet opens with its header row frozen and filter buttons
      on it; columns have fixed widths, Descriptor and Details the
      widest; the cells' language is none, so no spell check marks
      them; the font is fixed so that a line's height is known.
      `<host>_noctuary.ods` opens on Overview, `<host>_noise.ods` on
      Noise. No sheet is protected.
    - The workbook's metadata names the analyser and its version, the
      creation time in UTC and a title naming the host and the
      workbook, and no person or account.
- **Names.** The run folder is `noctuary_<yyyyMMddTHHmmss>Z` in the
  output parent. The outputs are `<host>_timeline`, `<host>_noise`,
  `<host>_accounts`, `<host>_accounts-noise` and `<host>_overview`, the
  host as the host facts give it, characters other than letters, digits
  and `-` written `_`, and no host part where it was not determined. The
  run folder also holds `native\<tool>\` (RECmd's two readings of a hive
  in `replayed\` and `unreplayed\` under it), `filters\`, the copy of
  the case indicator file, `run.log` and `not-read.csv`, listing what
  was found and not read (its path in the input, its source path, its
  artefact and the reason).
- **A run that stops** once its run folder exists writes its run log,
  naming where it stopped, and leaves the tool output written so far;
  the analyser's own outputs are written only by a run that reaches its
  end. A refusal before the run folder is made prints to the console
  alone (ADR 0003).
- **The overview** is a long-form table (Section, Item, Value, Count,
  Rests on), Warnings first.
- **The accounts output** has one row per active window and one per host
  running period, a `Kind` column telling them apart, sorted by start,
  with the fields Window (`W1`, `W2`, ...), Kind, Account, Logon
  session, Logon kind, Source host, Start, Start because, End, End
  because, Duration, Caveats and Source. Source host is the host the
  action that began a logon session came from, in the form `Host` gives
  it, empty for a local logon session, and `?` with a caveat for a
  remote one whose records do not name it (amended 2026-12-08; the
  column renamed from Remote host, amended 2026-12-12). An active
  window opens at a logon, unlock, resume, reconnect or switch back, and
  closes at a lock, sleep or hibernate, disconnect, switch away, logoff,
  shutdown or crash; a reconnect starts a new active window in the same
  logon session. With no closing record, an active window ends at the next
  shutdown, boot or sleep the input shows; with none, its end is not
  determined and it runs to the input's last record for attribution,
  saying so; likewise with no opening record. Every logon session opens
  active windows. Where a noise rule drops a logon session's logon row,
  its active windows go to the accounts noise file instead and give no
  row attribution by active window; definitive attribution is
  unaffected, and a row with an indicator match is never dropped.
- **The contract**: the column names and their order, every format
  above, the JSON Lines keys, the file names and the noise files' rule
  column. A new column is a minor release and goes before Source; a
  column removed or renamed, or a format changed, is a major one. Which
  rows appear, how records join, the wording of the Descriptor and
  Details, Criticality's level names and noise rules' names are not
  contract. Readers find columns by name.
- **A Timeline Explorer plugin and layout** of the analyser's own are
  released with it, optional: the CSV is complete without them. They are
  installed by hand, or fetched by the analysis machine's installer from
  the release (never kept by it), and released again with each release
  that changes the columns. The plugin's source is 0BSD, and code taken
  from Eric Zimmerman's plugin source code ships with its MIT notice.
  The plugin has one class for each output with rows (the timeline, the
  noise file, the accounts output, the accounts noise file), matching
  its header as written, its captions the column names; the overview
  opens as a generic CSV. It types `Time (UTC)` and the accounts
  output's `Start` and `End`, loads a "not determined" token as an empty
  cell and keeps `Time (host local)` as text, since a typed time with an
  offset is shown in the viewer's zone. Its default layout hides no
  column, gives Descriptor and Details the widest columns and `Time
  (UTC)` room for its full form, and names its rules `noctuary-<name>`,
  never `Format<n>`. It is unsigned; its SHA-256 is published with the
  release. No run loads it.
- **Colour** is on two cells of a row, never the whole row, and never
  the only sign of a value: each colour is the word in its own cell.
  - Tactics: the tactic the row's strongest technique serves in its
    action, where the knowledge base states which one; a light neutral
    fill where a row has tactics and the knowledge base does not state
    which one the action serves; no fill where a row has no tactic.
    Tactics are grouped by meaning, one hue for each group, lighter and
    darker shades within it; light fills under black text, at a
    contrast of at least 7:1.
  - Criticality: red for critical, lightening to white for
    informational; "not stated" has a neutral look of its own, never
    white, so that it never reads as low.
  - Indicator match has no colour of its own: its text and the row's
    criticality carry it.
  - In Timeline Explorer the colours are cell rules in the plugin's
    default layouts for the timeline and the noise file; the accounts
    outputs have none. A CSV opened without the plugin has no colour,
    and the analyser ships no global rules.
  - In ODS the Timeline sheet carries the same colours as
    standard ODF conditional styles, with fixed cell fills where Calc
    does not apply them; the Overview and Accounts sheets and the
    noise workbook have none (amended 2026-12-12).
  - The CSV, the JSON Lines form, the run log and the overview carry no
    colour. The README gives the legend: each colour, its word and its
    RGB value. The colours themselves are not contract.

### Consequences

- An analyst who wants a record's exact place, or an agent that checks
  a row against its records, runs with `-JsonLines`; the CSV names the
  artefacts only.
- Two files with no source path and the same name share one Source
  entry; the JSON Lines form's `Records` tells them apart.
- A line-by-line reading of the CSV, such as `grep` or `head`, splits
  a row whose Details runs to several lines; a CSV parser, or the JSON
  Lines form, does not.
- In Timeline Explorer, the analyst's own date format decides whether
  the fraction and `Z` of `Time (UTC)` show; the README is to give the
  format that shows them, `yyyy-MM-dd HH:mm:ss.fffffff K`. A layout the
  analyst has changed keeps its column order after an upgrade, so a
  column added in a later release lands at the end until that layout is
  removed.
- An analyst who opens the CSV in Timeline Explorer without the
  plugin, or in Calc, sees no colour; the Tactics and Criticality words
  carry the same information.
- Where the knowledge base does not state which tactic an action
  serves, the Tactics cell shows the neutral fill, and the release says
  so.
- With `-NoCsv -Ods`, the noise files are only in ODS, which a text
  search cannot read.
- In ODS, a Details of more than four lines shows its first four in
  the sheet, the rest held in the cell; a time shows to ten
  microseconds, the CSV and JSON Lines forms keeping all seven digits;
  an output past Calc's row limit is read across further sheets, which
  a sort or filter covers one at a time (amended 2026-12-12).
- Calc's import, with the character set left at Automatic, misread the
  CSV's UTF-8 in the project's test, so UTF-8 is to be chosen in its
  import dialog, and cells imported as text; the README is to say so
  when the pipeline is released.
- Each artefact's usual place, the host's zone setting and its clock
  changes, what opens and closes an active window, and which values
  lead Details for each kind of action, and which actions cross hosts,
  which values name each side and which name the same machine, are
  knowledge the analyser takes from its knowledge base; where it is not
  held, the release says so.
