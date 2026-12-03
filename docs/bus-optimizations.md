# What this build does about the bus (2026-12-04)

Four changes, each aimed at one thing: the bytes the card reads across PCIe
every frame on a 12 GB card (a 4070 Ti among them), where a shader's read of
the PC's memory is some 6.4 GB/s against the card's own hundreds. Each is
bounded, gives way to textures, and says what it does in the log, so a run
can judge it. None of them changes what is drawn.

## 1. The hot pages of windows are on the card (`DARNER_PAGE_BUFFERS=4`)

`darner play` (and the launcher, which reads its defaults) asks for page
buffers mode 4 now, not 3. Mode 3 leaves the windows the card has no room
for whole in the PC's memory, written straight into their tiles: no mirror,
no sends, but every read of them crosses the bus. Mode 4 is mode 3 and
`crate::hotpages`: every 30 frames the 64 KiB pages read most
(`crate::winreads`, on by itself with the mode) move to tiles on the card —

- at most 1 GB (`DARNER_HOT_PAGES_MB`),
- while the card's use stays 500 MB under its budget
  (`DARNER_HOT_PAGES_HEADROOM_MB`),
- with hysteresis (a page goes to the card at 16 KB read a frame
  [`DARNER_HOT_PAGES_MIN_KB`], stays until half that, and a waiting page
  outscores the coldest hot one by 2x before it takes its place),
- and they go back first when the texture queue wants the room: 64 MB a look
  (`DARNER_HOT_PAGES_SHED_MB`), and the whole over-line at once if the card
  is past its line.

What the CPU writes in a hot page is sent from its tile in the PC's memory
by the next submission's sends: the bus carries what changed, not what is
read.

**The line to read** (every 600 frames, at INFO):

```
hot pages (DARNER_PAGE_BUFFERS=4): N MB of window pages on tiles on the card (...)
a frame: read from the card A MB (hot pages B MB), from the PC's memory C MB;
card time saved about S ms a frame
```

`C` is what still crosses the bus; if the 1 GB cap binds (the line says
"at most 1024 MB" while the last look had room left), try
`DARNER_HOT_PAGES_MB=1536`.

## 2. Copies paged in the PC's memory move to the card when room appears

A copy of a title buffer that the card had no room for whole is held page by
page (mode 3), its tiles from the pool's heaps on the card while they have
room (2 GiB, `DARNER_PAGE_BUFFERS_MB`) and then from the PC's memory. Such a
copy kept its tiles there for good. The sweep that moves tiles was mode 2's
only; it runs in modes 3 and 4 as well now (`shadow::paged_sweep`): every 60
frames (`DARNER_PAGE_BUFFERS_MOVE_FRAMES`), at most 512 tiles
(`DARNER_PAGE_BUFFERS_MOVE_TILES`) of copies asked for in the last two
frames — tiles the card was never declared to write — move to the card,
which carries each whole once. A tile the card wrote stays where it is, and
nothing is unmapped (mode 3's rule). The room kept for copies not made yet
knows the pool's heaps in every mode now.

**The line to read**: the page-buffers line of the frame report ("moved from
the PC's memory to the card", counter 16) and the placement ledger with
`DARNER_MEMORY_REPORT=1`.

## 3. The lists' scratch is in CPU-mapped card memory (`DARNER_SCRATCH_CARD=1`)

The pooled scratch chunks of host lists (a draw's constants and its small
tables, at most 192 MB in all) are written once by the CPU and read by
shaders at every draw. In upload memory every such read crossed the bus; in
CPU-mapped card memory (a resizable BAR, `D3D12_HEAP_TYPE_GPU_UPLOAD`) they
read the card's own memory, and what crosses the bus is the CPU's write of
them, once. `=1` takes a discrete NVIDIA card with a resizable BAR and a
12 GB card's budget or more — the gate was 12 GiB of DXGI budget, which a
12 GB card does not report (a 4070 SUPER's budget was 11,229 MB); it is
10 GiB now. `DARNER_SCRATCH_CARD=0` is the A/B.

**The line to read**: `list scratch in CPU-mapped card memory
(DARNER_SCRATCH_CARD)` at the start.

## 4. Arenas of title memory by address are admitted under the copies' line

The arenas (`shadow::by_address`: the structures rays are traced through,
read with every step of every ray, and the directory) were given a side in
the card's own memory only while the card's use was under the texture
queue's line (80 % with frame generation). On a card whose textures stand at
that line, every arena made after them — the structures that arrive with the
world — spilled to the PC's memory, and a ray read the spilled ones over the
bus with every step. They are admitted under the copies' line
(`shadow::copy_line`, 97 % with `DARNER_CARD_ROOM_FOR_BUFFERS` on) now, as
the copies of title buffers are: a copy on the card is worth more than the
same bytes of textures, which the park keeps whole in the PC's memory and
gives way (`pool::park_card_target`). Their own cap (`DARNER_MEMORY_CARD_MB`,
4 GiB) and the spill path are as before.

**The line to read**: the by-address report ("N pages (M MB) in K arenas (X
MB on the card of at most Y, Z MB in shared memory)") — with ray tracing on,
`Z` should be small now where it grew before.

## What was looked at and left alone

- `DARNER_SEND_BAR` (send memory in the card's memory): measured a loss —
  filling it through the bus held the submitting thread 8-9 ms a frame
  against 3, while the card's copies fell 5.4 to 0.4 ms; the frame is the
  thread's, not the card's.
- `DARNER_WC_BAR` (write-combined copies one-sided in the card's memory):
  the same trade, and its writes-rest-on-the-card risk is the one
  `DARNER_WC_NO_BACK` already takes.
- `DARNER_WINDOWS_BAR_MB` for 12 GB cards: a mapped window holds all its
  bytes in the card's memory for its life; the hot pages hold only what is
  read, shed it when textures want the room, and send what changes — on a
  card this size they dominate it.
- `DARNER_SEND_MOST_MB`: refused with reason — it is not used with
  `DARNER_PAGE_BUFFERS` or `DARNER_RELAY_COPY=1`, both of which play sets.
- Finer fetches of shader writes (4 KiB hashes inside the 64 KiB pieces):
  the pieces' hash, compare and fetch are one machinery through the sync and
  lazy-compare paths; changing its grain is a measured project, not a step.

## How to A/B the whole build

Same save, same stretch, twice: this build against `DARNER_PAGE_BUFFERS=3
DARNER_SCRATCH_CARD=0` and the arenas' old line
(`DARNER_CARD_ROOM_FOR_BUFFERS=0` is *not* that — use a build from before
2026-12-04 for the arenas), medians of the ten-second lines, never means.
The frame-rate line's `copies` and card-time figures, the hot-pages line and
the by-address report together say where the bus went.
