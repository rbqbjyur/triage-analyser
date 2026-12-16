# The analyser

The language of the analyser's planned pipeline, in work and not yet
released: one Windows host's triage collection in, the Eric Zimmerman
command-line tools run over it, and a timeline of what happened on the
host out. A definition says what a term is; what the analyser does with
it is in `docs/adr/`.

Terms marked *(knowledge base)* belong to the domain of the curated
artefact knowledge base the analyser takes its knowledge from (not
public): the word and its meaning are that knowledge base's, given here
in the analyser's words. Where the analyser uses such a word for
something of its own that differs, the entry says how. Terms marked
*(provisional)* belong to that domain too, but the knowledge base has
not given its word yet; until it does, the word shown is the
analyser's own.

## Language

### Actions and records

**Action** *(knowledge base)*:
One occurrence of something that happened on a host, at the level an
analyst writes it up, such as a program running or an account logging
on. The knowledge base holds kinds of action, never an action; one row
of the timeline stands for one action.
_Avoid_: analyst-level event, event (for this)

**Activity** *(knowledge base)*:
A kind of action, never one occurrence of it: simple or composite.

**Simple activity** *(knowledge base)*:
A kind of action one row shows: one action on one host, shown by kinds
of record all written on that host (its traces).

**Composite activity** *(knowledge base)*:
Simple activities in order, each under a label of its own (a step), on
one host or across hosts, which no single record shows, such as a
logon session or a remote desktop session. Its anchor is the step
whose action dates it.

**Broader** and **narrower** *(knowledge base)*:
Of two activities: the broader is one every occurrence of the narrower
also is (an account logged on; an account logged on by remote desktop).
Nothing passes from the broader to the narrower, and a record that
matches the traces of both shows the narrower.
_Avoid_: general action, specific action

**Record** *(knowledge base)*:
One entry an artefact holds that a parser reads on its own, such as an
event record, an MFT file record, a registry key or value, a database
row or a log line.
_Avoid_: event ID (for a record), entry, item

**Event** and **event record** *(knowledge base)*:
An event of a Windows event log, named by its provider and event ID: a
kind of record, never an action or a row. One record of it is an event
record.

**Kind of record** *(knowledge base)*:
The records of one entity (an event, a registry key or value, a file, a
table, a stream) that tests on their fields select, such as a 4624 of
logon type 10. A value that would change what the action is makes
another kind of record, never a varying descriptor. A kind of record
shows a kind of action.

**Artefact** *(knowledge base)*:
A named set of files a collector takes as one thing, such as the event
logs or Prefetch. A record's artefact is the one whose files hold it.
_Avoid_: artifact (except in other parties' names)

**Trace** *(knowledge base)*:
A kind of record as it shows one simple activity: foundational or
complementary, which side of the action the host it is written on is,
the fields it gives, the field that dates the action, and whether it
is always written.

**Foundational** *(knowledge base)*:
Said of a trace that shows the action alone, or that is a member of one
or more of the action's foundational sets.

**Foundational set** *(knowledge base)*:
Two or more traces of a simple activity that together show the action
while no smaller part of them does. Each member is foundational,
though not enough alone.

**Complementary** *(knowledge base)*:
Said of a trace that adds to an action other records show, and that is
in none of its foundational sets: it never shows an action.

**The action's records** *(knowledge base)*:
The records an action rests on, foundational and complementary.
_Avoid_: sources, proof, evidence (for these)

**Occurrence** *(knowledge base)*:
Of a simple activity, the records one action wrote: a seed and the
records its grouping joins tie to it, each record in at most one
occurrence. Of a composite activity, its anchor step's occurrence and
the step occurrences its pairing joins tie to it. The analyser builds
occurrences from records by the knowledge base's rules.

**Seed** *(knowledge base)*:
The record an occurrence of a simple activity grows from: a record of
the first trace, in the activity's seed order, that the occurrence
holds. The other records join to it.

**Occurrence key** *(knowledge base)*:
Of a composite activity, the field of its anchor step's records each
value of which starts an occurrence of its own (one logon, two logon
IDs, two logon sessions).

**Shown occurrence** *(knowledge base)*:
An occurrence holding a foundational record that shows the action
alone, or every member of a foundational set. Only shown occurrences
are counted or paired.

**Record identity** *(knowledge base)*:
Two records with equal values in the fields the knowledge base names,
within what it says (one log file, one hive's two readings), are one
record read twice, never two actions.
_Avoid_: duplicate (for this)

**Written at** *(knowledge base)*:
Said of a trace whose records are written at a later action's
occurrence rather than at their own, such as those written at the next
start after a crash. Such an occurrence has no own time and is placed
just before the occurrence it is written at.

**Given values** *(knowledge base)*:
The values a record gives its action, from the fields its trace names.
Which of them matter on the action's row, and in what order, is the
activity's detail: a rank for each value, the fields that carry it,
and the conditions under which that order holds.
_Avoid_: key values

**Tells apart** *(knowledge base)*:
Of a simple activity, the fields whose values differ between two of its
occurrences, read from the traces named; none where nothing in them
does.

**Descriptor** *(knowledge base; the analyser's differs)*:
In the knowledge base, an activity's label: the phrase for the kind of
action, the same whichever foundational set shows an occurrence, naming
no value a record gives. The analyser's Descriptor, the timeline
column, is the short phrase that says what one action was, written for
its kind of action and filled from the row values; an indicator match
expands it, by a prefix, an addition or a change, with what it matched,
such as the indicator's behaviour or the name matched, as a sign of
that behaviour, never as proof; it never replaces it.
_Avoid_: Map/Tag, tag, label (for the analyser's), description, event
name

**Details**:
The row values an analyst needs to read the action, each value once,
in the order of the activity's detail; also the timeline column that
holds them.
_Avoid_: payload, fields, key values

**Row values**:
A row's values, taken once from the given values of its records when
they are joined, deduplicated and cleaned up, each still known by the
field and kind of record it came from. Every later step reads them,
never the records again.
_Avoid_: compiled values (compiled is said of the C# helpers)

**Row**:
On its own, always a timeline row. It stands for one action, whether
one record shows it or several, from one artefact or more.

**Source** (the column):
The timeline's last column: a quick reference to the artefacts an
action rests on, as one analyst tells another where it was found, each
by a source reference.
_Avoid_: proof, evidence, origin, provenance, citation

**Source reference**:
One entry in Source: an artefact's file, by its name where that name is
unique in the input and the file sits in its usual place, else by its
source path; a file with no source path (a loose file, a collection
entry with no manifest row) by its name alone; with, in brackets, the
event ID, table or key its records come from where the file holds more
than one, such as `Security.evtx [4624]`. It does not locate a record.

**Record locator**:
Where one record a row rests on sits in the kept tool output: the
output file and the record's line, row or item. Given only in the JSON
Lines form of the analyser's outputs.
_Avoid_: source reference (for this), citation

**Source path**:
The path a file had on the examined host, as the collection records
it. A loose file has none known.
_Avoid_: logical path, original path, source (alone)

**Usual place** *(knowledge base)*:
Where a file of an artefact sits on a host by default: where its maker
writes it with no setting changed, on a given release. A place that is
not usual is configured, a backup copy, inside a previous installation,
an older release's layout, or anywhere a user or a program puts it.

**Join** *(knowledge base)*:
How records tie to occurrences: a grouping join ties records of one
action into one occurrence; a pairing join ties occurrences of two
steps of a composite activity, never records. To join is to put
records together by one; the analyser joins the records of one action
into one row.
_Avoid_: correlation, merge, combine, aggregate

**Window** *(knowledge base)*:
The most seconds a join's two records' times can be apart, with what
it rests on. Where none is stated, a join by time or by shared values
is incomplete, never unlimited; a join by an identifier is bounded by
the identifier itself.
_Avoid_: time limit; window (alone, for the analyser's spans: active
window, date window)

**Identifier** *(knowledge base)*:
What a field's value identifies, such as a logon session, a process or
an address, which a join by identifier compares.
_Avoid_: connector

**Equal under** *(knowledge base)*:
Of an identifier: two of its values that a named comparison (host name
forms, hexadecimal case) holds equal identify the same thing.

**Mismatch** *(knowledge base)*:
Of a join: what it means when the two sides' values differ, where a
source or a run says so; not stated where nothing does.

**Within one logon session** *(knowledge base)*:
A join's constraint: both records fall inside one logon session on
their host, from its logon to its end.

**Own time** *(knowledge base)*:
Of a simple activity, which of its records' times dates the action when
several are found, in order of preference; otherwise its seed's
trace's time; none where that time is not held.

**Written time** *(knowledge base)*:
Of an occurrence, the earliest time its records were written, which
places it in order; as against its own time, which dates the action.

**Record-written time** and **action time** *(knowledge base)*:
What a time marks: when the record was written, or when the action
happened, started or ended.
_Avoid_: the record's own time, the action's time

**Join rule**:
The analyser's rule, written from what the knowledge base holds of how
records belong together, saying which records make one action's row.
What it states (the values two records must share, their order, their
window, each record's role) is the knowledge base's; the analyser
decides only how a rule is written down and applied.

**Cross-reference** *(knowledge base)*:
A tie, by an identifier or shared values, from an action to a record of
another action whose values it takes without that record becoming one
of its records, such as a process start's parent or the account behind
a logon ID. The record cross-referenced keeps its own row.
_Avoid_: link, join (for this), reference, lookup

**Role of a field** *(knowledge base)*:
Whose value a field holds in its event's action: the party it names
(an account, a group, a logon session, a remote desktop session, a
host, a process), as which side (acting, acted-on, source,
destination, linked, runs-as), and in which form (a name, a domain, a
SID, a logon ID, an address and others). A field may have several; a
field whose values name no party has none.

**Acting** and **acted-on** *(knowledge base)*:
Of a field's role: the party that did the action, and the party it was
done to. A host's side is source or destination instead.
_Avoid_: subject, target

**Special value** *(knowledge base)*:
A value a field holds that is acted on as written in practice: one
that holds nothing (a dash, an empty value, a null GUID), or one that
names the host the record is written on (a loopback address, the
host's own name), so the action does not cross hosts.

**Tool output** *(knowledge base)*:
What a tool writes for one run, in its own form, before the analyser
transforms it: all of it, one format or one column. Within the
analyser, the one form it reads from each tool (ADR 0010), a working
file for its own outputs. Nothing the analyser writes itself is tool
output, nor is a tool's console-log file.
_Avoid_: native output, full native output, raw output, EZ output

**Noise** *(knowledge base)*:
What, under a condition the knowledge base states, is routine or benign
activity rather than anything an analyst needs; never "safe to drop"
in general: what the analyser drops is its own rule's doing.
_Avoid_: benign (as a term of its own), normal, whitelisted, false
positive

**Indicator** *(knowledge base)*:
A condition on one row's values that a source holds as a sign of bad
behaviour, as STIX, ATT&CK and Sigma use the word: never proof that the
behaviour happened, never an action, and never a value that goes stale,
such as a hash, an address or a domain. Its behaviour, techniques and
criticality are the knowledge base's statements on it.
_Avoid_: IoC, detection, alert, rule (for this)

**Indicator match** *(knowledge base)*:
A row's match on an indicator, or on a case indicator: matched, not
matched, or unknown where a test reads a value the row's record does
not hold. It applies only to a row holding a record of a kind the
indicator tests. Never a verdict that an action was malicious.
_Avoid_: known-bad, hit, detection, alert, finding

**Criticality** *(knowledge base; the analyser's rules added)*:
How far a match calls for an analyst's review, on Sigma's five levels:
informational, low, medium, high and critical. The knowledge base
states it on a condition that can mark a row, never on a kind of record
or an action alone; where no condition matches a row, its criticality
is not stated, never informational. The analyser's own rules: a row's
criticality is the highest of its matches, a case indicator's is
critical, and "not stated" sorts after every level.
_Avoid_: priority, severity, confidence, score, tell scale

**Strength** *(knowledge base)*:
Of an ATT&CK technique's tie to a record or an action: how far it shows
the technique, ranked by whether the tie shows it by itself. A tie with
no strength is not judged, never the weakest.

**Tactic an action serves** *(knowledge base)*:
Of the ATT&CK tactics a technique sits under, the one a recorded action
shown by that technique is for (a scheduled task registered serves
Persistence; one run serves Execution). ATT&CK never says which;
where the record does not tell, it is none, and where nothing is held,
not stated.

**Certainty** *(knowledge base)*:
How firmly a claim of the knowledge base is established, read from its
grade, how it was derived and how far it reaches.
_Avoid_: confidence

**Evidence** *(knowledge base; the analyser's differs)*:
In the knowledge base, what a claim rests on: a statement's citations.
The analyser also uses the word in its forensic sense, for the data
taken from a host that an analyst is given; a collection is that data,
and the records an action rests on are the action's records.

**Known reason** *(knowledge base)*:
An operating-system or configuration reason, held in the knowledge
base, why an artefact or a kind of record is not on a host: not on that
release or edition, off by default, not configured, not installed.
Never usage.

**The knowledge base**:
How the analyser's text names the curated artefact knowledge base it
takes its knowledge from; at first mention in public text, "a curated
artefact knowledge base, not public".

**Unreviewed test**:
A test the analyser's project ran on another party's tool and sent to
the knowledge base, with its input, output and process, on which the
knowledge base has not yet decided.
_Avoid_: finding

### Inputs

**Input**:
What the analyst gives a run as evidence: one path, and what it brings
with it. Case indicators are given beside it.

**Case indicator**:
A literal value the analyst gives a run for one case, such as a file
name, an address or an account, matched against the values of the
run's rows before any noise rule drops one. The knowledge base keeps
the word and never holds one.
_Avoid_: IoC

**Collection** *(knowledge base; the analyser's reaches wider)*:
In the knowledge base, what a collector took from one host in one run.
The analyser also calls a mounted image's Windows disk volume a
collection: one host's artefacts in a recognised form, however packed.
_Avoid_: source, source folder, dataset, case

**Form**:
The layout a collection is in: a collector's (latro's, Velociraptor's,
KAPE's) or a plain Windows layout. Zipped, split or extracted is how a
collector's output is packed, not a form.
_Avoid_: kind, type, input form

**Loose fallback**:
How the analyser reads an input in which it recognises no collection:
each file by its file type alone, with no collector's record behind it.
_Avoid_: fallback (alone), folder mode

**Loose file**:
A file given outside any collection, or beside one. Its host is the
analyst's placement, and its source path is not known.
_Avoid_: associated file, companion file

**Duplicate**:
A loose file whose SHA-256 equals that of a file in the collection.
_Avoid_: copy

**Transfer wrapper**:
Compression around one file, added to move it, such as a `.gz` around
a downloaded file. It is neither a form nor a way of packing a
collection.
_Avoid_: archive, container

**Split zip**:
One collection's zip delivered as numbered zip parts (`.zip.001`,
`.zip.002`, ...).
_Avoid_: split set, segments, joined zip

**Zip part** *(knowledge base)*:
One numbered file of a zip split across several. A disk volume is
always called a disk volume.
_Avoid_: volume, part (alone)

**Extracted collection**:
A collection's zip unpacked into a folder before the run.
_Avoid_: extracted folder

**Collection root** *(knowledge base)*:
The top folder of a collection, zipped or extracted, where the
collector's own records sit.

**Drive folder** *(knowledge base)*:
A folder below the collection root that stands for one of the host's
drives (latro's: the drive letter as the first folder).

**Mounted image**:
A disk image the analyst has mounted, given at the root of its Windows
disk volume.
_Avoid_: volume root, image root

**Manifest** *(knowledge base)*:
A collection's own list of the files it took or set out to take, and
what happened to each, such as latro's `collection.csv`.

**Collector's log** *(knowledge base)*:
A collector's own log of its run, such as latro's `.log`, with its
reference hashes where it printed them.
_Avoid_: companion log, the log (alone), the collector's run log

**Outcome** *(knowledge base)*:
A manifest's word for what happened to one file: the collector's own
words, kept as written.
_Avoid_: status, result (for this)

**Uncollected file** *(knowledge base)*:
A file a manifest names that the collector wrote no copy of.
_Avoid_: collection gap, gap (alone), missing file

### Intake

**Intake**:
The analyser's checking of what it was given against the collector's
own records, before anything from it is analysed.

**Reference hash**:
A SHA-256 the collector recorded outside the files it describes, such
as its log's line for a zip or for each zip part. A manifest's per-file
hashes are not reference hashes.
_Avoid_: source hash, expected hash, known-good hash

**Verified**:
Said of a collection that matches its reference hash at intake: a zip,
or a collection whose collector's own records hold a reference hash
for it. A split zip is verified only when every zip part is.

**Unverified**:
Said of a collection or loose file that no reference hash vouches for
at intake, always with its reason: no reference hash (a zip without
one, loose files, a split zip with a zip part lacking one, an extracted
collection, whatever per-file hashes it holds inside it), not verified
by the analyser (a mounted image), the collector's records not held
(where what a collector's own records hold is a knowledge gap), or
intake not checked (skipped at the analyst's request).

**Check**:
One named thing a run establishes, with a status of its own.
_Avoid_: test

**Fails the check**:
Said of what disagrees with the record it is compared against: a zip
or zip part against its reference hash, a split zip against the zip
parts its log lists, an entry of a zip with no reference hash against
its CRC-32.

**Not passed**:
Said of a check that could not establish what it checks, whatever the
reason. It is never a pass.

**Processing**:
The second of the two checks a run's verdict rests on, after intake:
that everything the run read went through its tool and into the
outputs without error, the records each file holds written out by its
tool, each tool's output read, every record accounted for, and the
outputs written. It says nothing of what the collection holds.

**Tied**:
Said of the collector's log, which belongs to the zip or zip parts its
hash lines name. A log that names no hash is not tied.

### Times

**Tool reading**:
A time or value a row carries under a tool's own column name, word for
word and named as that tool's, because what the column holds is not
yet known. No meaning is claimed for it.
_Avoid_: reading (alone), raw value, observation

**Time label**:
The tool and output column a row's time was read from, word for word,
such as "EvtxECmd TimeCreated". It claims nothing about what the time
marks.

**Row time**:
The time a row is sorted by.

**Zone basis**:
What a time's zone rests on: UTC as the knowledge base states it, UTC
by the analyser's own test not yet reviewed, host local time or the
analysis machine's local time as the knowledge base states it, or
unknown zone.

**Unknown zone**:
Said of a time whose zone is not established.
_Avoid_: unknown time zone

**Host local time**:
A time given in the examined host's own zone.
_Avoid_: local time (alone)

**Date window**:
The optional start and end, in UTC, that an analyst sets for a run,
limiting the run to what falls between them, or, for a time not known
to be UTC, to what could fall between them in some zone from UTC-12:00
to UTC+14:00.
_Avoid_: date range, time window, window (alone)

### Knowledge a release carries

**Knowledge snapshot**:
Everything the analyser takes from the knowledge base for one
release, at one point in time: each item in the analyser's own words,
with the knowledge base's answer on it and that answer's certainty, or
with the analyser's own unreviewed test it rests on, and each needed
item the knowledge base does not hold. It stays with the project; the
release's code carries what it relies on.
_Avoid_: knowledge cache, export, knowledge table

**Point in time**:
The revision of the knowledge base a knowledge snapshot was taken at.
A run names it.
_Avoid_: knowledge version

### What a run cannot say

**Caveat**:
The analyser's own wording on a row, naming something the row rests on
that is not settled, such as a time whose zone is not known to be UTC,
a test of the analyser's own not yet reviewed, a descriptor resting on
knowledge whose certainty is not settled, a file whose collector's
outcome is incomplete or size changed, records that may repeat another
file's, or a field the row's record left out that indicators read, one
caveat for the field however many indicators it left untested.
_Avoid_: warning, note, marker

**Not determined**:
What the analyser writes where it cannot establish a value, always
with its reason: the knowledge it needs is not held, what would show
it was found but not read or was unreadable, or the input does not
show it. It is never a guess and never left empty. A descriptor whose
knowledge is not held is shown by its stand-in instead. A side of an
action that crosses hosts is shown as `?` instead, its reason in the
row's caveats.

**Knowledge gap**:
Knowledge a release's design needs that was not held when the release
was built. A release names each one it has.
_Avoid_: gap (alone)

### Scope and what a run finds

**In scope**:
Said of an artefact in the overlap of latro's artefact scope (what it
collects and what it cannot) and what the Eric Zimmerman command-line
tools fuligin installs read: the scope of the 2.x releases as a whole.
What one release reads is "read by this release"; what one run needs,
"needed by the run".
_Avoid_: coverage, supported

**Found**:
Said of an in-scope artefact in the input, in the collection given or
among the loose files read with it. It says nothing of whether it was
read or what it held.
_Avoid_: present, available, collected, parsed

**Not in the input**:
Said of an artefact the release reads with nothing of it in the input.
It says nothing of the examined host or of how the collection was
made.
_Avoid_: missing, absent, not found, gap

**Not read**:
Said of a file or folder in the input whose records the run does not
take in, always with its reason: given to no tool, its tool gone
without at the analyst's request, or its tool's output not taken in.
_Avoid_: empty, skipped, ignored

**Unreadable**:
Said of a found file that the analyser or its tool could not read.

**Unaccounted for**:
Said of something in the input that nothing accounts for.

### Filtering

**Filter**:
What limits a tool's run to what the timeline needs (the event set,
keys, paths, the date window), whether the tool applies it during its
run or the analyser after it.
_Avoid_: selection, scope

**Filtered out**:
What a filter leaves out.

**Event set**:
The events, each by its channel, provider and ID, whose records a
release can make rows from.

**Noise rule**:
The analyser's rule, written from a condition the knowledge base
holds, that keeps noise off the timeline.

**Drop**:
What a noise rule keeps off the timeline.
_Avoid_: filtered out (for this), removed

### Accounts and hosts

**Logon session** *(knowledge base)*:
The span of one logon of one account on one host, from its logon to
its end: a composite activity.
_Avoid_: session (alone)

**Account** *(knowledge base)*:
A security principal (an account, a group or another principal), local
or domain, as a host's records name it. It is never the account the
analyser runs as.
_Avoid_: user

**Lock**, **unlock**, **sleep**, **resume** and **hibernation**
*(knowledge base)*:
A session locked and unlocked; the host entering sleep or hibernation
and resuming from it: simple activities, each with its traces.

**Boot** *(knowledge base)*:
The span from one start of the operating system to its next shutdown,
restart or crash. A fast-startup shutdown and start, and a hibernation
and its resume, lie inside one boot: the kernel is not started again.

**Running period** *(knowledge base)*:
A span in which the host was running, from a boot, a resume or a start
from fast startup to the next sleep, hibernation, fast-startup
shutdown, shutdown, restart or crash. Between running periods it was
asleep, hibernated or off.
_Avoid_: power period, uptime, session

**Active window**:
A span in which one account on the examined host is taken as able to
act: inside a logon session, outside any lock, sleep or hibernation.
The analyser builds its active windows from the knowledge base's
activities that make a session active or inactive and that start and
stop the host; the knowledge base holds no active window itself.
_Avoid_: window (alone), session

**Attribution**:
The account or accounts a row names as having acted, with its
attribution basis. It is always about accounts, never a host or a
threat actor.
_Avoid_: potential attribution, actor attribution, temporal correlation

**Definitive attribution**:
Attribution where the row's own records name the account, in a field
or through a cross-reference the knowledge base holds to a record that
names it. It names the account the records name, not the person at the
keyboard.

**Attribution by active window**:
Attribution where no record names the account, so the row names every
account with an active window containing its time, bar the active
windows in the accounts noise file. It says who could have acted, not
who did.

**Attribution basis**:
What a row's attribution rests on: definitive, by active window, or
not determined.

**Accounts output**:
The analyser's output of the accounts that had active windows on the
examined host, with those active windows, and of the host's running
periods.

**Examined host**:
The one Windows machine whose artefacts a run reads.
_Avoid_: analysed host, target, endpoint, machine (alone)

**Crossing action** *(knowledge base)*:
An action that involves another host besides the one whose records show
it; the role of the traces written on each host says which side it is.

**Source host** and **destination host** *(knowledge base)*:
The host an action that crosses hosts starts from, and the one it
reaches.
_Avoid_: SRC, DEST, origin, client, server, target, peer, other end

**Remote host** *(knowledge base)*:
Of a logon session, the host at its other end, seen from the host it is
on: its source host, named by its logon's host fields.

**Intermediary** and **last hop** *(knowledge base)*:
A host an action that crosses hosts passes through between its source
and its destination, such as a Remote Desktop Gateway, a relay or a
jump host.

**Analysis machine**:
The Windows machine a run executes on, where the tools are installed.
It is never the examined host.
_Avoid_: workstation, analysis host

**Host basis**:
What the examined host's name rests on: a SYSTEM hive inside the
collection, one beside it, one among loose files in an input with no
collection, the collector's log tied by hash, or the zip's or folder's
name; for other loose files, the analyst's placement; otherwise not
determined.
_Avoid_: host source

**Host role** *(provisional)*:
The kind of machine the examined host is in its network, such as a
workstation, a member server or a domain controller.
_Avoid_: server type, machine role

**Host facts**:
What a run establishes about the examined host, such as its name, its
Windows release, its time zone and its host role, each with what it
rests on.
_Avoid_: host profile, target info

### Runs

**Prompted run**:
A run given no parameter bar the ones that only choose how its output
looks; it asks the analyst for its input and its date window.
_Avoid_: interactive run, interactive mode

**Unprompted run**:
A run given any parameter bar the ones that only choose how its output
looks; it never asks the analyst anything, and needs its input given.
_Avoid_: unattended run, command-line run, batch mode

**Display**:
The full-screen view a run shows from its first question to its last
frame where a terminal that takes VT sequences reads its output: its
questions, its settings, its progress, what the collection holds, its
warnings and failures, and its counts. It never shows rows.
_Avoid_: dashboard, live view, TUI, interactive mode

**Line mode**:
The run's output as lines that scroll (its questions, step lines,
Warnings, counts and result block), used where the display is not:
off a terminal, without VT, or when asked for.
_Avoid_: plain mode, fallback, text mode

**Refusal**:
The analyser declining a run before any analysis, because of how it
was called or of the input given (what it holds, or where it is): a
usage error. A refused run's verdict is STOPPED.
_Avoid_: rejection

**Tools folder**:
A folder holding the Eric Zimmerman tools as Get-ZimmermanTools lays
them out, given for a run in place of looking the tools up.

**Output form**:
The shape of one tool output that the analyser reads: a CSV's header,
or the keys of a JSON record, as tested. An output in a form not
tested is not read. It is never a collection's form.
_Avoid_: output version, format (alone)

**Dirty hive** *(knowledge base)*:
A registry hive whose transaction logs hold data not yet written into
its primary file.

**Replay** *(knowledge base)*:
A tool's applying a hive's transaction-log entries to its primary
file's data, in memory or into a copy.

**Replayed reading** *(knowledge base)*:
A dirty hive read after a tool replayed its transaction logs. It says
nothing of whether every entry the hive needed was applied; which logs
were is what the tool's output says, where it says it. A clean hive has
one reading, and neither this term nor unreplayed reading applies to
it.
_Avoid_: recovered, replayed (alone)

**Unreplayed reading** *(knowledge base)*:
A dirty hive's primary file read as it is, no log entry applied, its
logs missing or skipped by an option. Two readings of one hive in one
run are its replayed and unreplayed readings.
_Avoid_: clean, raw, unreplayed (alone)

### Outputs

**Output parent**:
The folder a run creates its run folder in.
_Avoid_: output folder (for this)

**Timeline**:
The analyser's main output for one examined host: its actions, one row
each, in order of row time, each row naming last the artefacts its
records come from. It is never a super-timeline.
_Avoid_: super-timeline, merged timeline, unified timeline, report

**Overview**:
The analyser's output that sums up one run for the analyst: the host
facts, its rows counted, those with an indicator match and those at
each criticality level, the case indicators matched and not matched,
the indicators that could not be tested, the DFIQ part, what the run
read, verified, could not read and does not know, and what its noise
rules dropped.
_Avoid_: summary, report

**Run folder**:
The folder one run creates for its outputs and records: the analyser's
outputs, the tool outputs, the filters it writes, the run log, the
list of what was found and not read, and a copy of the case indicator
file where one was given.
_Avoid_: output folder, results folder

**Noise file**:
The analyser's output of the rows its noise rules dropped, in the
timeline's columns, with one more naming the rule that dropped each.
Kept for checking; not read by default.

**Accounts noise file**:
The analyser's output of the active windows of logon sessions whose
logon row a noise rule dropped, in the accounts output's columns, with
one more naming the rule. Those active windows give no row attribution
by active window.

**Run log**:
The analyser's own plain-text log of one run, kept with its outputs.
_Avoid_: run record, the collector's log

**Working folder**:
The folder the analyser makes for one run, in the system's temporary
folder, to hold the evidence files it extracts from a zip for its tools
and the few it copies; removed at the end of the run. Only the run
folder is kept.
_Avoid_: temp folder, scratch folder

**Staging**:
Making an evidence file ready for a tool, with its source path recorded
against it where one is known: giving the tool the file where it is
(the usual case), extracting a zip's entry into the working folder
under its path and name in the zip, or, only where a tool cannot read
the file as stored, copying it there (a hive to be read without its
transaction logs, a name the tool does not accept).

## Relationships

- An **Input** holds at most one **Collection**, and any number of
  **Loose files**; an input with no collection is read by the **Loose
  fallback**
- A **Collection** is in one **Form**
- An **Artefact** is held as one or more files; a **Record** comes from
  one **Artefact**
- A **Record** may show more than one **Action**, and is then in one
  row for each
- A **Kind of record** shows a kind of **Action** as a **Trace** of its
  **Activity**; an **Action**'s records include at least one
  **Foundational** record or a whole **Foundational set**, and any
  number of **Complementary** records
- An **Action** is one **Occurrence**, its records tied by **Joins**;
  it has one **Descriptor** and its **Details**; both, and every check
  on a row, are read from its **Row values**
- A **Collection** or **Loose file** is **Verified** or **Unverified**
  at **Intake**; only a **Reference hash** makes it verified
- A row has one **Row time**, with its **Time label** and **Zone
  basis**
- A row has one **Criticality**, the highest of its **Indicator
  matches**; a row matching a **Case indicator** has an indicator match
  and is critical
- An **Indicator** applies only to a row holding a record of a kind it
  tests

## Flagged ambiguities

- "Associated file" (the collector's log and the files beside a
  collection, taken together) is no longer a term: the two are handled
  apart, and the collector's log is the collector's own record.
- "Source" names neither the input nor a collection: an input is what
  the analyst gives, and the records an action rests on are the
  action's records.
- A check that fails has one of three consequences: nothing is
  analysed and the verdict is FAIL (a zip's or zip part's hash), the
  input is refused and the verdict is STOPPED (a split zip not
  complete and in order; likewise two collections in one input), or
  one file is left unread and processing fails (an entry of a zip
  with no reference hash failing its CRC-32).
- STOPPED covers a run refused before it began as well as one cut off
  before its work was done; a hash mismatch is FAIL, never STOPPED.
- "Verified" and "unverified" are said only of what is given at intake,
  never of a tool or its output.
- "Basis" never stands alone: a zone basis, an attribution basis and a
  host basis are different things. "Time kind" is no longer a term: it
  named the time label, what a time marks and the zone basis at once.
- "Gap" never stands alone.
- What a filter leaves out is never a drop, and a feature taken out of
  the analyser is "removed", never dropped.
- The console header's Host and Account fields name the analysis
  machine and the account the run executes as; the timeline's Host
  column names the examined host, or the source host and destination
  host of an action that crosses hosts, and its Account column the
  accounts its records name.
- "Timeline" alone is the analyser's output; the Windows artefact is
  always "Windows Timeline".
- "Session" never stands alone: an active window is not a logon
  session, and a logon session may hold several active windows.
- "Window" alone is the knowledge base's limit on a join's times; the
  analyser's spans are active windows and its date window.
- "Workstation" is said only of a host role, never of the analysis
  machine.
- A criticality is not certainty: it says how far a match calls for
  review, never how firmly the knowledge behind it is established.
- "Finding" is not used in the analyser's outputs: a test of its own
  not yet reviewed is an unreviewed test.
- "Descriptor", "Collection" and "Evidence" are the knowledge base's
  words that the analyser uses for something of its own as well; each
  entry says how.
