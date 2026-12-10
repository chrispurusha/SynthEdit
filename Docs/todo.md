SynthPatchLibEdit TODO

Things to do. ONE LINE PER ITEM - keep it that way.
Measurements, reasoning and completed-work narrative go in findings.md, NOT here.
Built-but-unchecked work goes in to-test.md.

CT (priority order)

- Minitaur (layout rebuilt and checked 2026-12-10, findings): Legato Glide CC 83 always answers 2 - check by ear with Glide on; name CCs 26, 31, 64, 80, 85, 103-106, 112 (EG hold times? from the Minitaur Editor or by turning the GLIDE-shift functions with the log open); presets (128, program change, v2.1) and the panel restyle
- Minitaur: look at Moog's own Minitaur editor for ideas (CT 2026-12-10) - which parameters it shows and how it groups them, as ideas only; nothing from it goes into the public repo
- Minitaur CC map editing (idea): Moog's "Set MIDI CC Map" SysEx (F0 04 08 18, findings 2026-12-10) - read only from Moog's own zip, never sent until the format is confirmed; could let the app restore a factory map
- Next week (CT 2026-12-10): optimisations and architecture improvements across the projects, and code shared into SynthLib (the parts reader, layout parsing, MIDI port choice) - see SynthLib/TODO.md
- App icon still reads "Synth Edit" (CT 2026-12-08): asking the original creator for a SynthPatchLibEdit version (Resources/Assets.xcassets AppIcon; the Windows exe has none yet)
- The to test items below, need to go into a to-test.md, similar to G2-Edit.
- Corruption on Voyager panel - corrupted name string. Possible when merging MIDI note data from Ableton whilst changing parameters.
- Pulse 2: layouts/pulse2.txt is generated from Pulse2Alike (2026-12-10) and reads and writes the edit buffer whole. Still to do: controllers for live edits (every parameter has one - from Waldorf's published CC chart, repo is public), so a knob moves the sound at once rather than as a whole sound every 0.5 s
- Pulse 2 sound dumps (CT 2026-10-17): request and save single sounds and DUMP ALL SOUNDS as .syx through the layout, the way the other synths back up; Pulse2Alike will import them for A/B against the instrument

- Hardware-patch plug-in (CT 2026-12-10, idea): like Moog's Minitaur plug-in, a VST3/AU that keeps a hardware synth's patch in the DAW project and sends it to the instrument when the project loads, for every device with a layout - the patch saved with the song, not in the synth's memory
- With it: presets held in the plug-in (our collection), sent to the hardware's edit buffer on a program change from the host, so the DAW selects sounds without storing them in the synth

Converge on the AllAlike panels (CT 2026-11-23; after the current priority) - the rules are AllAlike/Docs/panel-layout.md

- Supernova II in full: rebuild layouts/sn2.txt from Sn2Alike - the same tabs, sections, names, order and colours, and the program dump map from its patch code (sn2.txt today is two CCs and no SysEx); confirm on the hardware
- Restyle the existing layouts (Voyager, Minitaur, Z1, Kronos) to the AllAlike rules: controls left to right in signal order, uppercase section titles, the shared section colours (PLAY rose, OUTPUT sage, CONTROL wheat, PLUG-IN steel blue), global settings as the last tab
- New layouts generated from an Alike's tables where SynthPatchLibEdit has none: Nord Lead 3, Supernova II and Pulse 2 done 2026-12-10
- Renderer to match (decide whether to share through SynthLib): two-option flip buttons, a list only for 3+, OFF/REST/BYPASS dimmed, values in units while dragging, text shrinking to fit, grey only for unavailable
- Layout keywords the above needs and the parser lacks: a section colour by shared name, a unit or law per dial (ms, Hz, dB, semitones), a button kind for two-option controls
- Apply the AllAlike work to SynthPatchLibEdit (CT 2026-12-08): each Alike's parameter tables, program dump map and hardware link become that instrument's layout and librarian here - Supernova II (Sn2Alike), Virus TI (TiAlike), Pulse 2 (Pulse2Alike), Nord Lead 3 (Nl3Alike), Prophecy (ProphAlike)
- Virus TI: a new layout generated from TiAlike's pages - CCs, single dump request and parse, parameter changes, the edit buffer only; justified from Access's published SysEx documentation
- Librarian from the Alikes' hardware code: send to the edit buffer, store to a slot (one flash write, confirmed), request and back up a bank, names - Pulse2Alike's Store Sound to Slot and Restore are the model
- Generate layouts from an Alike's tables rather than copy them by hand, so a correction in one reaches the other (ask before adding a tool - repo is public)
- Test without hardware first: drive a layout over IAC against a software emulation of the instrument where one is on this machine (kept off the repo), then confirm on the real instrument
- With the same test rig: layouts from the makers' published MIDI specs for Virus A/B/C, Waldorf microQ and Microwave XT, and Nord Lead 2X - instruments no Alike covers yet

Nord Lead 3 (layouts/nl3.txt, generated from Nl3Alike 2026-12-10)

- The four slots (A-D, each its own sound and MIDI channel): the editor reads and edits slot A only (request byte 00, channel 2) - add a slot choice that sets both the channel and the request's slot byte, or one tab per slot
- The 51 parameters with no controller are read-only: send them as a whole program to the slot (command 30 back, the instrument plays it from the next note) - the librarian's send-to-edit-buffer, built generically
- Store to a memory location and bank backup (request 31 bank program), names through the same bitstream reader
- Panel: switches of two options as flip buttons, the morph pages' -128..127 amounts, values in units (Nl3Alike's formatters)
- Where the generator lives: it is in Claude's scratchpad, reading AllAlike/Nl3Alike/plugin/nl3Params.c and nl3Plugin.c - repo is public, ask before adding it as a tool

Bugs


- Ultimately, a plugin similar to Minitaur, which could restore the full state of a synth from Ableton/Cubase project would be great. Long term plan...
- For voyager, controls are being sent, but not sure we're sending patches from files correctly. ...or when we request a patch to save, it's not the edit buffer patch maybe. I pulled a patch (SubAqWithPascal.syx - currently on my desktop, but when I send back to Voyager, the filter Voyager shows is 
- Voyager APPLIES Filter Cutoff from an incoming Panel Dump (audible) but goes on REPORTING the old value - a Panel Dump reports the pot, not the loaded patch, so a restore must show the file rather than re-read
- Device > MIDI Ports... (SynthLib's midiPortDialog, 2026-09-11) is the device UI SynthPatchLibEdit lacked: input and output chosen per device configuration, overriding the layout's midiPort - built, NOT yet opened on screen or tried against a synth
- MIDI channel is now chosen in the MIDI Ports dialogue (Auto/1-16, SynthLib 1a1b4fa, 2026-09-12): a fixed channel overrides the identity reply's and the layout's, and stops the CC auto-correct; Auto keeps both - check it with a no-identity device whose first guess is wrong
- Scan to FIND the synth, not just the loaded layout's (owner likes it, wants more thought): send the identity request, match the reply against EVERY identity-capable layout and switch to the one that answers. Open questions: several layouts answering at once; the port choice is saved per layout scope, so which scope a scan uses; switching layout under unsaved edits; the no-identity devices (Voyager, Minitaur) can only be found by listening for their own traffic
- CHECK ON HARDWARE (built 2026-09-12): a no-identity synth (Voyager) shows 'Sending to X - not verified' in MIDI Ports until a knob is turned on it, then 'Connected: heard from it on Y'
- CHECK ON HARDWARE (built 2026-09-12): an identity synth whose reply arrives on another input than the chosen one now connects, and MIDI Ports says 'heard on Y (not the chosen Z)'
- Finish the race review: synthBackup.c's 154 statics, the panel dial values and the name cache were not examined - see findings 2026-09-02
- CHECK BY EYE (built 2026-09-12): with the Voyager loaded and no Program Change seen, Prev and Next show as dim labels with no button face; after a program change on the synth they become buttons
- CHECK ON HARDWARE (built 2026-09-12): Voyager with a complete name cache, connect without a Program Change - a uniquely named patch shows 'Preset N (by name)' in grey and Prev/Next work; a duplicated name (e.g. two INITs) stays unknown
- CHECK ON HARDWARE (built 2026-09-12): change preset on the Voyager, or with Prev/Next - the label turns white 'Preset N' once the dump's name agrees with the cache; Store Patch to Current Slot... is refused in every other state, with the reason
- CHECK ON HARDWARE (built 2026-09-12, ONE flash write): Store Patch to Current Slot... on a confirmed preset, after an edit and after a rename in SynthPatchLibEdit - confirm dialog names the slot, the write lands, the cache takes the new name
- CHECK ON HARDWARE (Z1, built 2026-10-07): connect to a Z1 just powered up (on A000) with no name cache - the label shows "A000 (by name)" after one Program Dump; with Program Change Transmit off it says so instead
- CHECK ON HARDWARE (Z1, built 2026-10-07): set a non-default Program Bank Select Map on the Z1 (e.g. B = 0/5), reconnect - Prev/Next and Load from Bank still land on the right bank - LOW PRIORITY (owner 12-10): the setting was not found on the panel; the map is read fine (A Off/Off, B 0/1)
- CHECK ON HARDWARE (Z1, built 2026-11-07): a step between two programs of the same name still says unconfirmed (A000 -> A001 "Desert Winds" confirmed white 12-10)
- Z1: Multi Set name and arpeggio pattern name - shown nowhere yet, and not editable
- CHECK BY HAND (Z1, built 2026-10-25): Arpeggio > Pattern > Grid after a Sync - the cells and Vel/Gate bars match the Steps pages; click and drag along a row sets the tones, a drag across the bars draws Vel/Gate, and the Z1 plays the edit; steps past Pattern Length dimmed
- Z1 Arpeggio > Steps > 13-18: step 15 (a117-a122) reported on the wrong page; z1.txt and the parser both put it on 13-18 (checked 2026-11-07) - look on screen for where it shows
- Section titles (built 2026-11-07, every Z1 page): titles for the Voyager, Kronos, Minitaur and Supernova II layouts
- Rows wider than the window run off the right edge (Z1 Control > Controllers, Multi Timbre MIDI Filter): wrap a section's dials, or split those rows narrower in the generator
- Grid/table control for the other big tables (User Scale 2, user group names, program-select maps): the `steps` element covers bit rows and bars; these want a value-per-cell table
- CHECK BY HAND (Z1, built 2026-10-20): in Multi mode on the Z1, turn a timbre's knob - the matching Timbre tab follows; edit Multi Effects and Arpeggio from SynthPatchLibEdit and hear them
- Z1: Global's User Scale 2 (128 notes), the 16 user group names and the MIDI program-select maps - tables too big for dials (see the grid/table item)
- CHECK BY HAND (Z1, built 2026-10-07): drag the envelope points on EG 1-4 and Amp > EG - times move sideways, levels up and down, Shift locks to one direction; the dials follow
- Z1: the PE knobs' Parameter list beyond entry 158 names the current oscillator model's own parameters; it shows "OSC Model n" for now

SynthLib

- Maximise the C and reduce the C++ (CT 2026-10-21): port src/fileBrowser.cpp, bankBrowser.cpp and prefs.cpp to C; plugin/synthlibPluginVst3.cpp and the VST3 views stay C++/Obj-C++ as the SDK's interfaces require

Kronos

- CHECK ON HARDWARE: press COMBI / PROG on the Kronos - the top tab row should follow (Mode Change, func 4E); clicking a top tab should switch the Kronos's mode
- CHECK ON HARDWARE: AL-1 dials beyond Filter A/B Cutoff (only those two are hardware-confirmed); try a few per page, both EXi slots
- CHECK ON HARDWARE: turn a slot-1 knob on the Kronos while the EXi 2 tab is open - slot 2's display must not move; switching back shows the new slot-1 value
- Graphical envelopes: a generic `graph type=envelope` layout element built from existing dial ids, drag handles editing those dials (model: G2-Edit render_envelope_graph); AL-1 EG pages (one row tall, across the top, dials down a row), AMP, and the Z1 EGs
- Step Seq: a draggable 32-bar graph for the step values (room on the Step Seq 2 page)
- LFO waveform, keyboard-track curve and filter-routing pictures as simple line drawings
- Note-length values (LFO MIDI Sync Base Note, Step Duration: 0..9 = 1/32..1/1) show as numbers - find the names
- Pitch intensities show the raw -151..151 sent; the Kronos displays -48.00..+48.00 - scale the display
- Global pages: request + decode the Global dump (Current Object Dump obj 3, 24620 bytes) into its own cache, dials tied to it; generate ~220 params (TYP 15) from Korg's Global table, laid out on the Korg editor's own 13 Global pages
- HD-1 pages (started 2026-10-20): generator to write in ~/Documents/ClaudeFindings/SoundQuest-RE/tools (hd1tmpl.py reads Patch.sqt: key = TYP,SOC,SUB,PID lo/IDX hi; pages 1-68 mapped, see findings); addresses from Prog_HD-1.txt; AMS names from SysExEnums; OSC 2 = TYP+1, dump +466 but zones interleave, so generate OSC 2 pages rather than a variant; give HD-1 sections showIfDumpSize 3706 and AL-1 4960 (check the decoded sizes on the Kronos first)
- Remaining EXi engines' pages (MOD-7, CX-3, STR-1, MS-20EX, PolysixEX, SGX-1, EP-1, HD-1), then Combi and Global
- Raise PANEL_MAX_SECTIONS (64; 45 used) before more engines - first move each dial's own copy of its value names to shared names=@list references, as the memory cost scales with it
- Store Patch / bank operations for the Kronos (Object Dump protocol), not just the edit buffer

Supernova II

- layouts/sn2.txt is generated from Sn2Alike (2026-12-10): reads A000 and sends edits to the edit buffer. Still to do:
- The three oscillator Shape switches (stored as type codes 0, 1, 4) and Unison (voices in bits of byte 238 with a flag): a layout way to map a choice to non-contiguous stored values
- Name editing, Store to a memory location (command 02 writes flash - one write, confirmed), and bank backup through the librarian
- At connect the current program is unknown, so A000 is shown whatever the instrument is on until it or the app changes program: settle it by name against the kept bank, as the Z1 does (startupProgram, synthComms.c notes §101)

- First see whether the layout format can describe a device with no single-parameter message, where an edit sends the whole edit buffer (two messages) and fields share bytes
- Then take the panel from Sn2Alike's pages, values in their units where Sn2Alike shows them
- The same for the other devices the plug-ins have taught us about: Nord Lead 3, Virus TI, Pulse 2 - each a layout, the maps in each Alike's docs; buttons of two options flip rather than open a list
