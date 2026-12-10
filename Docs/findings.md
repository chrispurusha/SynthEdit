SynthPatchLibEdit FINDINGS

Completed work, measurements, and the traps that cost real time.
One entry per finding, newest first.


2026-12-10  PULSE 2: A LAYOUT GENERATED FROM PULSE2ALIKE (ITS OWN USB PORT "Pulse2")
------------------------------------------------------------------------------------------------------
layouts/pulse2.txt: Pulse2Alike's pages bar GLOBAL, 85 dials, each placed at its sound byte with the raw value of
its lowest step as `offset`. Through `dumpFormat parts` with one message: Sync asks for the edit buffer
(F0 3E 16 7F 00 7F 00 F7), and an edit sends the whole sound back addressed 7F 00 - never a slot - with two
additions to the format (panelConfig.h notes §65): `*` in a send copies the reply's byte (the device byte), and
`dumpChecksum 1` appends the sum of bytes 1-134, low seven bits.
- Reading: "SWEET SYNC", all 85 values equal to Pulse2Alike's p2dump copy of the same edit buffer.
- Editing: every dial set one step off, sent as one sound, read back exact; restored, and the whole edit buffer
  (the 43 bytes with no dial too) came back byte for byte as before.

2026-12-10  SUPERNOVA II: A LAYOUT GENERATED FROM SN2ALIKE (TM-1 SELECTOR 4, CH 7)
------------------------------------------------------------------------------------------------------
layouts/sn2.txt (was two dials): Sn2Alike's pages bar GLOBAL, 162 dials, each placed in the program by the byte,
mask and offset Sn2Alike reads it from. The app gained `dumpFormat parts` (panelConfig.h notes §65, synthComms.c
notes §109): a program in two messages (02 main, 1F extension), and an edit sends both back to the edit buffer
(00 then 1E, format 09), never to memory.
- Sync asks for bank A (F0 00 20 29 01 24 06 12 05 F7) and keeps program 0: "Sintillator M-Wh" in ~15 s. All 162
  values agree with an independent decode of the same program in the owner's backup.
- The request names bank A as 05; the program dumps that answer carry bank byte 00.
- An edit reaches the sound: Filter Type to HPF from the app took 50-400 Hz down 44 dB (recorded on QU-24 inputs
  11/12, /Volumes/ext-ssd/Captures/SynthPatchLibEdit/sn2_*.wav), and back restored it.
- The first edit replaced what the edit buffer held (the first take was 7 dB louder than every take after the
  send): the app's whole program goes in. Stored programs are untouched.
- Banks (later the same day): the instrument sends Bank Select LSB alone (CC 32, A-H = 5-12) and then the program
  change from its panel, and its bank replies carry that number as their bank byte (a Total dump numbers them from
  0). The app asked for bank A on EVERY program change - 43 s of SysEx, which the owner saw as the instrument
  "transmitting a lot" - and showed bank A's program whatever the bank. Now every bank read is kept (synthComms.c
  notes §110): A001 and A002 from the copy, B000 "Filtered H2O" after one request for bank B, B005 and A005 from
  the copies, the names all as the owner's backup has them. Owner confirmed: the instrument followed the app to
  A005, and the app followed a step made on the instrument's panel.
- Identity: no reply on the wrong selector position, so the layout first used channel 7 with `channelDetect no`.
  On the right one it answers F0 7E 06 06 02 00 20 29 01 00 24 00 28 00 00 00 F7 - device byte 06, the Global
  MIDI channel less 1 - and the layout now connects by it.

2026-12-10  NORD LEAD 3: A LAYOUT GENERATED FROM NL3ALIKE, CHECKED ON THE INSTRUMENT (TM-1, CH 2)
------------------------------------------------------------------------------------------------------
layouts/nl3.txt: Nl3Alike's pages and sections (bar its GLOBAL plug-in page), 112 dials, 61 with a controller,
every one with its field in the program dump. Two generic layout features were added for it:
- `dumpFormat bitstream` (panelConfig.h notes §62, synthComms.c notes §107): the reply matched by its command
  byte (20), the payload from byte 41 read as a stream of 7-bit bytes into a 191-byte body, fields most significant
  bit first, the name plain bytes at 7. Sync reads "TD Style Lead" and all 111 fields.
- `ccShare` (panelConfig.h notes §63, synthComms.c notes §108): the instrument divides 0-127 into equal shares for
  every switch and the filter type, and for Vibrato Amount, which it stores 0-100 (CC 1 stores 0, 2 stores 1, 33
  stores 26, 127 stores 100). Sent as the middle of the share, read back by share.
Every controller dial was set one step off and read back from a fresh dump, then restored: all 60 agree.
`supportsKorgProgramDump no` is needed, or connecting starts the Korg name sweep against the NL3.
TRAP: a stray CC on channel 11 from another source on the TM-1 made the app "auto-detect" channel 11 (midiComms.c
notes §22) and send every edit there - the edits looked accepted and the dump showed none of them. Fixed:
`channelDetect no` (panelConfig.h notes §64) keeps the layout's channel; nl3.txt has it.

2026-12-10  Z1: HARDWARE CHECKS ON THE TM-1 (SELECTOR 1, CH 4)
------------------------------------------------------------------------------------------------------
Driven through the backdoor, which gained NAV <delta> (the Prev/Next buttons) and a name/program/certainty
line in DUMP for it. Confirmed on the Z1:
- Connect on A000 with the name cache: "A000 (by name)"; on A127 "Ana+VPM": "A127 (by name)".
- Next A000 -> A001 "Desert Winds" (a name also in bank B): "(unconfirmed)" for a moment, then confirmed.
- A127 -> Next -> B000 "Syndicate Lead" confirmed, Prev back to A127 confirmed.
- OSC 1 tab and Model page follow the type: A127 reads VPM after Sync; setting Std switches the tab label
  and the Model page's controls at once, and back. Insert 1 the same (Ensemble -> Over Drive -> back).
- Global write: Master Tune 100 -> 101 held through a Sync (which re-reads the Global block), put back to 100.
- Store Patch to Current Slot: refused on A127 found "by name" (asks to confirm with Prev/Next); after
  reselecting A127 the dialog named A127 ("Ana+VPM") and stored. A same-data write: the program reloaded
  afterwards matches the values before it on five pages, so it proves nothing was damaged, not that bytes moved.
- The store now waits for the Z1's reply (synthBackup.c notes §139). Stored A127 again: "Stored - the synth
  confirms A127 now holds the edit buffer." under Store Patch to Current Slot - the Z1's Write Completed (0x21).
- Program changes from the Z1's panel (+/- and the bank button): "(unconfirmed)" then confirmed, across
  banks, at three quick steps a second - once nothing echoed the Z1's MIDI back to it.
- Connect with the edit buffer renamed (A014 "Unison Lead" -> "Xnison Lead", not written): "A000 (assumed)";
  Store to Current Slot refused ("only assumed, because the synth powers up on it"); Next went straight to
  A001 "Desert Winds", confirmed, discarding the rename.
TRAP: with Ableton Live open on the TM-1, the Z1's own program dumps were fed back into it (it answered
"Data load completed", func 0x23, which it sends only on RECEIVING a dump). Each echoed dump overwrote the
Z1's edit buffer with the PREVIOUS program, so the label jumped back to it ("by name") after fast steps and
after the bank button, and the Z1 really was playing the old program's data. Not an app bug. A 0x23 in the
log while the app sent no dump means a MIDI loop. midiComms.c now logs the source port of every SysEx.
A Current Program dump is 659 MIDI bytes, 574 decoded; a numbered Program Data Dump 668.


2026-10-20  Z1: MULTI SET AND ARPEGGIO PAGES, ONE CACHE PER DUMP BLOCK
------------------------------------------------------------------------------------------------------
layouts/z1.txt has two new top tabs. Multi: Common (pitch bend, scale, controllers, linked arpeggio),
Timbre 1-6 (one page, the other five as pageVariants 16 dump bytes / 27 IDs apart) and Effects (Insert 1/2,
Master, EQ, as in the Program). Arpeggio: the edit buffer's pattern settings and its 36 steps, six to a
page; a step's Tones read as x/- per tone, highest first. Each reads its own dump block (49 00 asked with
19 00; 6B 00 asked with 36 00).

Checked on the owner's Z1 through the Cirklon, edit buffers only, each put back byte for byte afterwards:
- PARAMETER CHANGE GROUPS. Multi Set is group 2 and the arpeggio pattern group 3 - the Korg spec's table
  has them the other way round, and defs.h had copied its binary "10"/"11" as hex 0x10/0x11 (unused).
  Neither group sends a Data Load reply to a Parameter Change.
- From SynthPatchLibEdit: Timbre 2 Detune set to +3 reached the Z1 at Multi dump byte 35 with Timbre 1 untouched,
  and stayed +3 on its tab after switching to Timbre 1 and back; Arpeggio Sort Off reached byte 18.
- The Timbre 1/2 values, Effect 1 = Phaser and Effect 2 = Chorus all matched the raw dump.

Code that went with it (synthComms.c notes §93, §104, §105):
- Each dump block now has its own cache. Before this, an edited Global/MIDI dial was written into the
  PROGRAM cache at its own offset (Master Tune over the program name's first character, back on the next
  variant switch). showIf, variantShowIf and tabLabel read the section's own block.
- Incoming Parameter Change for any group finds pageVariant copies and caches, as group 1 did.
- Signed whole-byte dials are cached too, so an edited Transpose/Detune survives a tab switch.
- PANEL_MAX_SECTIONS 256 -> 512 (276 used), PANEL_MAX_PAGE_VARIANTS 8 -> 16 (8 used by the Z1).

Not seen: at connect only the Global and MIDI replies came back; Multi, Arpeggio and the startup probe's
program dump did not, until Sync from synth asked again. Requests sent back to back seem to be dropped
while the Z1 (or the Cirklon in front of it) is still answering one. Fixed the same day: block requests
now go one at a time (synthComms.c notes §106), and a fresh connect fills Multi and Arpeggio with no Sync.


2026-10-07  Z1: EVERY PROGRAM PARAMETER, SIGNED ENCODING, BANK TRACKING, ENVELOPE GRAPHS
------------------------------------------------------------------------------------------------------
layouts/z1.txt now covers the whole Program: all 13 oscillator models (OSC 1 and, as a pageVariant, OSC 2),
the 15 insert effects (Insert 1, and Insert 2 as a pageVariant) and the 3 master effects, Effect send and
2-band EQ, controllers and the 5 PE knobs, and the parameters the hand-written pages lacked. Pages follow the
Z1's signal path (Mode | Area | Page). The generated parts sit between BEGIN/END GENERATED markers and say
so; value text comes from shared lists (names=@v...).

Checked on the owner's Z1, edit buffer only, A005 "Digital Dulcimer" reloaded after every change:
- SIGNED PARAMETERS. F1 Hi Int written +41 with wireSigned=1 (wire 29 00) read back +41 from a fresh dump.
  The old "positive Int writes clamp to 0" (2026-07-13) was the offset encoding, not the firmware: every
  signed dial now has wireSigned=1 and its dumpOffset.
- ExID ADDRESSING. OSC 2 Semi Tone from the OSC 2 tab sent 190 and read back; Plucked Damping on OSC 1 sent
  2756 (2048 + 708); Ensemble Speed on Insert 1 sent 7124 (3 x 2048 + 980); Over Drive Drive on Insert 2
  sent 8993 (4 x 2048 + 801). All read back from fresh dumps; switching tabs re-reads each slot.
- OSC 2 DOES NOT EXIST behind a physical model (OSC 1 Brass..Bowed): a parameter sent to it is ignored, so
  the OSC 2 tab is now hidden then (variantShowIf). Likewise Insert 2 behind a double-size Effect 1 (11-14).
- BANKS. The Global/MIDI dump (0E 01) gave this Z1's Program Bank Select Map: A Off/Off, B 0/1, Program
  Change Transmit on. 0/1 + PC5 went to B005; a bare PC5 from B stayed in B; 0/0 + PC5 went to A005. So Off
  means "not transmitted" and a silent bank is still selected with the declared default.
- CURRENT PROGRAM. Found by name at connect (A005, B005), confirmed after each program change.

- GLOBAL AND MIDI. Read from their own dumps (dumpBlock, 51 00 / 51 01): Master Tune 440.0, Global MIDI
  Channel 4 (matching the 0x33 SysEx channel), Program Change Transmit on. Not written to.
- ENVELOPES AND KEY TRACKING draw from the dump's values (graph sections): EG 1-4, Amp EG, filter and amp
  key tracking, OSC pitch slope.

Built, not yet seen on hardware: Prev/Next across A127/B000, Store Patch to Current Slot on a confirmed
Korg slot, the A000 startup check on a freshly powered Z1, envelope-graph dragging (todo.md).

2026-10-05  KRONOS: FULL AL-1, THREE-LEVEL PAGES, MODE FOLLOWING, EXi SLOTS
------------------------------------------------------------------------------------------------------
Where the Kronos stands, and what is still open (the open items are also in todo.md, "Kronos").

AL-1, complete for the engine itself. layouts/kronos.txt carries every AL-1 parameter: 586 dials, one
per row of the AL-1 table in Korg's Prog_EXi.txt (SysEx Documentation 2.1) less its 23 fixed-zero rows.
TYP/SOC/SUB/PID/IDX, range and dump bits come from that table; dump offset = 2908 + its OFS. The block
is GENERATED by a tool kept outside this repo - regenerate it, do not hand-edit it. Pages and
placement follow the Korg editor's own AL-1 pages (LFO 1/2 ... Filter Mod), each dial where that
editor puts it, kept in proportion on an 11 x 9 grid; Step Seq's per-step table is turned on its side
over two tabs. Value names and which dials are switches come from the same editor's lists.
Hardware-confirmed: Filter A/B Cutoff only. Values read back plausibly from real programs (The
Sublime Mariner, JMJ THEREMIN), which exercises every dump field, but no other dial has been turned.
NOT done: the section every EXi engine shares (AMS Mixer 1/2, 3-band EQ, Common KeyTrack 1/2,
Pan/Output, per-slot transpose and zones - Prog_EXi_Common.txt), graphics, note-length names, the
-48.00..+48.00 pitch-intensity display.

Three rows of page tabs (panelConfig.h notes §46). A page may be a path, "Prog | EXi 1 | LFO 1/2",
each level its own row; a device with flat page names keeps its single row (checked with the Z1).
Top row = the Kronos's mode switches ("modeTab" lines: Set List, Combi, Prog, Seq, Sampling, Global,
Disk), all shown whether or not pages exist. It follows Mode Change (func 4E) / Mode Data (42, asked
for with Mode Request 12 on every state-dump request), and clicking a top tab sends Mode Change.
Seen working: the reply to Mode Request moves the tab on connect. NOT yet seen: following a
front-panel mode press (needs someone at the instrument).

Both EXi slots from one set of dials ("pageVariant", panelConfig.h notes §48): the EXi 2 tab shows
EXi 1's pages retargeted to TYP 12 and dump +1052. SynthPatchLibEdit now keeps its own copy of the Program
dump (synthComms.c notes §90), written back on every edit and every incoming Parameter Change, so
each slot keeps its own values - checked on JMJ THEREMIN, slot values swapped and restored. The slot
tab names the engine loaded ("tabLabel", from Algorithm Type at 2857 / 3909) and AL-1 pages only
show for a slot holding AL-1 ("showIf", notes §49): JMJ THEREMIN's slot 2 is Off, and before
showIf its "values" were AL-1 dials reading an empty slot.

Smaller fixes the same day: Kronos program names padded with NULs showed trailing "?????"
(extract_prog_info() now stops at the first NUL); layout files gained names=@list, appending list
lines, dumpSigned=1 and 32 tokens per line; the backdoor command channel is live only with
SYNTHPATCHLIBEDIT_BACKDOOR=1 (graphics.c notes §19) after a test instance's DEVICE command switched the
owner's own session to another synth.

Next: Global (needs the Global dump - object 3 - requested, decoded and cached separately before its
pages can show real values; then pages after the Korg editor's 13 Global pages), the shared EXi
section, the other engines (raise PANEL_MAX_SECTIONS first, 64 with 45 used), graphics.


2026-09-12  CURRENT PRESET FROM THE PATCH NAME, AND STORE TO CURRENT SLOT
------------------------------------------------------------------------------------------------------
The Voyager never says which preset it is on. SynthPatchLibEdit only knew when a Program Change went past, so
Prev/Next were often dead. Now each Panel Dump's name is also matched against the name cache. A name
that belongs to exactly one preset makes that preset current; two or more leave it unknown. The panel
shows "Preset N (by name)" in grey beside Sync, and Prev/Next work from it.

What that match is worth is tracked as a certainty level (types.h notes §5). A match by name alone is
a guess: a patch loaded from a file, or a stale cache, can carry the same name. A preset counts as
Confirmed only when a Program Change is seen AND the next dump's name agrees with that preset's cached
name. The label is then white "Preset N".

Store Patch to Current Slot... (File menu, beside Store Patch to Bank...) writes the edit buffer back
to that preset. Following the owner's "not 100% sure → don't", it refuses anything short of Confirmed,
and says why. After the confirm dialog it checks again on the dump it is about to write: the same
preset must still be Confirmed, and the dump must carry the same name. The rules are in synthComms.c
notes §87-§88 and synthBackup.c notes §135-§136. Built, not yet checked on the hardware (todo.md).


2026-09-02  RACE CONDITION REVIEW - PARTIAL, AND NOTHING BROKEN FOUND YET
------------------------------------------------------------
Same method as the GenBridge and G2-Edit reviews: establish the threads, then map shared state onto
them. This one is INCOMPLETE and the coverage is stated at the end - it found no defect, which is a
weaker claim than "there is none".

THE ARCHITECTURE, which is the thing to know before reading any of the rest:
  midi_read_cb() DISPATCHES INLINE. dispatch_sysex(), dispatch_cc() and dispatch_program_change() all
  run on the CoreMIDI callback thread, and there is NO MIDI -> UI queue at all - only gToMidiThread
  going the other way. So every incoming message mutates shared state directly on the CoreMIDI
  thread while the render thread reads it. That is the same shape as EmuUtility, and deliberate for
  the same reason: what SynthPatchLibEdit reports upward is coalescing dirty state, which must collapse N
  updates into one redraw, and a queue would enqueue N.

CHECKED, AND SOUND - recorded so nobody "fixes" them:
  - gDevice.progName is written on the CoreMIDI thread by three separate paths
    (set_prog_name_display, extract_prog_info, synth_decode_moog_name) and read by synth_render on
    the render thread. It IS raced, and the effect is cosmetic rather than dangerous: every one of
    the three bounds its characters at < size-1 and only ever writes '\0' at the last index, and the
    array starts zero-initialised - so the final byte is permanently NUL and a reader can never walk
    off the end. The worst case is one frame showing a new prefix with an old tail.
    That safety is a consequence of the bounds discipline rather than of anything that says so; a
    fourth writer that filled the array to the brim would remove it silently.
  - The backup/sweep state machine spans both threads BY DESIGN and says so
    (synthBackup.c:174-181): gBackupBatchActive is _Atomic, the CoreMIDI thread copies, and the
    main thread branches. Not an oversight.

NOT EXAMINED, and worth saying plainly:
  - The 154 file-statics in synthBackup.c individually - only the batch flag and the sweep entry
    points were traced.
  - The panel dial VALUES, written from dispatch_cc/dump decode on the CoreMIDI thread and read by
    the renderer. Expected to be the benign scalar case, but not verified dial by dial.
  - The name cache and its on-disk half.
  - synthComms.c's 46 statics.

WHY IT LOOKS BETTER THAN GENBRIDGE DID: the two-thread split here was designed in from the start and
is commented at the points where it matters, where GenBridge grew its worker and its editor around a
processor that began single-threaded. The seven races fixed in GenBridge were all in state that
predated the thread that came to touch it.

2026-09-09  METAL ONLY ON macOS - THE WHOLE PROJECT, NOT JUST THE PLUG-IN

SynthLib's renderBackendSelect.h now defines SYNTHLIB_NO_GL_BACKEND on every Apple target, so the
OpenGL backend is left out of the build entirely: renderBackendGL.c compiles to nothing (the guard is
inside the file, because SynthLib/src is a synchronized folder in the Xcode projects and a build
script cannot exclude it), renderBackend.c does not declare its table, and gfx_backend_available()
answers false for it. The default backend follows the platform: Metal on Apple, OpenGL elsewhere.

THE MENU ITEM IS GONE with it. "Use Metal Renderer (on restart)" / "Use OpenGL Renderer (on restart)"
offered a switch to a backend that is no longer linked. Only the greyed "Renderer: <name>" readout
stays, so there is still a way to see what drew the window.

THE WAY BACK IS A REBUILD, not a preference, and that is a deliberate step down in convenience:
prefs.txt's renderBackend key cannot select a backend that is not in the binary. SYNTHLIB_ALLOW_GL_ON_APPLE
restores it. That switch also answers renderBackendGL.c's own argument for staying alive on macOS -
running the two renderers against each other on one machine is the cheap way to prove the Metal port
moved no pixel, and it is still possible.

NOTHING IN renderBackendGL.c WAS DELETED and nothing should be. It is the whole renderer for the
Windows and Linux versions to come, it is OpenGL 1.1 with no platform in it, and it is what #else
selects everywhere that is not Apple.

AND THE MENU THAT HELD IT WENT TOO (2026-09-09). The Experimental menu existed for one thing - the
OpenGL/Metal choice - so once macOS became Metal only there was a whole top-level menu carrying a
single greyed "Renderer: <name>" line. Both are gone; the About box has printed the renderer all
along (synthlib_about_text()), which is where that information belongs and where it now lives alone.


2026-09-12  MIDI PORTS STATUS: HONEST FOR NO-IDENTITY SYNTHS, AND THE INPUT FALLBACK
------------------------------------------------------------------------------------------------------
A synth that answers no identity request (Voyager, Minitaur) used to report "Connected" the moment an
output was chosen, with nothing verified. The status now says "Sending to X - not verified" until the
synth's own traffic - a CC, a program change or SysEx - arrives, then "Connected: heard from it on Y".

An identity reply from an input other than the chosen one was dropped silently; it is now a fallback,
taken only if nothing answers on the chosen input, and said so in the status. The same fix got
EmuUtility's E5000 connecting through a Cirklon, which delivers its MIDI 2 input as "Port 2".
Both built, not yet checked on the hardware (todo.md).


2026-09-12  PREV / NEXT LOOKED MORE CLICKABLE WHEN THEY WERE NOT
------------------------------------------------------------------------------------------------------
With the program unknown (a Voyager never reports one until a Program Change is seen) Prev and Next
are rightly inert - but they were drawn with the "disabled" face RGB_GREY_3, which on the dark palette
IS the background grey, and draw_button() picks its label colour for contrast with the face: white. So
an unavailable button showed a brighter label than an enabled one's black. Unavailable nav buttons are
now their label alone in RGB_GREY_5, no face and no outline (draw_nav_button(), synthGraphics.c); Sync
from synth gets the same treatment when disconnected.

## 2026-12-10: Minitaur layout's controller map is the Voyager's

- Connects on its own USB port ("Moog Minitaur"), channel 11, and answers `F0 04 08 1B 00 00 F7` with a burst of
  69 CCs: 1, 3, 5, 7, 12, 13, 15-31, 33, 35, 37, 39, 44, 45, 47, 49-65, 70-73, 80-83, 85-87, 89-92, 103-108, 112.
  That answer re-armed the request (synthComms.c notes §71) - 102 requests in half a minute, fixed.
- The layout carries the Voyager's map: three oscillators, noise, external, octave switches on CC 74-79. 14 of its
  controllers (CC 6, 8, 9, 10, 11, 14, 67, 68, 69, 74-79, 84, 88) are not in the Minitaur's answer, and 14 of the
  answer (1, 33, 64, 89-92, 103-108, 112) are not in the layout. Agree so far with Moog's published chart: Cutoff
  19/51, Resonance 21/53, the two envelopes 23-31 (LSB +32), LFO rate 3/35, glide 5/37, volume 7/39, VCO levels
  15/47 and 16/48, VCO 2 frequency 17/49 and beat 18, VCO waves 70 and 71 (0-63 saw, 64-127 square), LFO clock
  divider 86. The rest is to be mapped from the official manual's CC table (Appendix) or by turning each knob on
  the instrument with the app's log open - online copies of the table are column-scrambled.
- The CC map can be changed on the instrument (Moog forum thread "Can you edit Minitaur's CC implementation?",
  forum.moogmusic.com/t/20788): Moog's Minitaur_Sysex_Commands.zip (2018) has "Set MIDI CC Map", F0 04 08 18 ... F7;
  a user found the data to be 01 00 <cc> <internal parameter> (00 = unmapped; CC 78, 79, 7B reserved for CV), many
  to one either way, and listed about 50 internal parameter numbers (11 Cutoff, 12 Resonance, 41 Mod Wheel). Moog's
  own documentation of it is "forthcoming". The owner's unit uses the factory map (CT, 2026-12-10), so its
  answer IS the factory map, and the layout follows the factory chart. Manuals and that zip:
  moogmusic.com/downloads/?product=Minitaur (the list loads by script - open it in a browser).
- Layout rebuilt the same day from Moog's own chart (the manual's CC table, read from a PDF copy with its columns
  intact, and the v2.1 addendum): 37 dials on OSC / FILTER / ENV / MOD / GLOBAL. All read from one state request;
  all set from the app and read back from a fresh answer, then restored. Clock Div (21 divisions) and Bend Up/Down
  (8 ranges) are equal-share switches. VCO 2 Level is 7-bit (no LSB sent). Legato Glide (CC 83) always answers 2
  and is unconfirmed. CCs 26, 31, 64, 80, 85, 103-106, 112 are answered but not in the chart. Two bugs found on
  the way: `supportsKorgProgramDump` had defaulted on, so Sync ran a Korg name sweep at the Minitaur; and once off,
  "no Moog dump, no Korg dump" was taken for the Kronos protocol, so Sync sent Kronos requests - the Kronos test now
  also needs no stateRequestSysEx (synthComms.c notes §56).
