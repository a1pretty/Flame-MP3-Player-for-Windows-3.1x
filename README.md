Flame MP3 Player 1.32 - MP3 player for Windows 3.1
==================================================

Flame MP3 Player plays MP3 files on Windows 3.1, including the "modern"
files that WinPlay3 refuses: variable bitrate (VBR) files and files that
start with an ID3v2 tag (title, artist, cover picture...).


WHAT IT PLAYS
-------------
  * MPEG-1, MPEG-2 and MPEG-2.5 audio, Layer I, II and III
    (.MP3, .MP2, .MP1, .MPA), 8 kHz to 48 kHz, mono or stereo
  * Constant and variable bitrate (Xing, Info, LAME and VBRI headers):
    correct playing time and seeking in VBR files
  * Tags: ID3v2.2, 2.3 and 2.4 (also with unsynchronisation, extended
    headers and big cover pictures), ID3v1, APE and Lyrics3 tags are
    skipped instead of being played as noise
  * Gapless playback: the silence LAME adds at the start and end of a
    file is removed
  * Damaged frames are skipped, playback carries on


REQUIREMENTS
------------
  * Windows 3.1 or 3.11 (standard or 386 enhanced mode)
  * A 386 processor or better (the decoder uses 386 instructions)
  * A sound card with a Windows wave driver (Control Panel > Drivers)

Decoding MP3 is hard work for old PCs. Version 1.31 does the busiest
parts of the decoding in 386 assembly language and needs about a third
of the processor time of 1.30. The sound is the same (at most one
step in 65,536 different, too small to hear).

Processor work for one second of 128 kbps stereo MP3, counted in
instructions (roughly DOSBox "cycles"), for the decoding alone;
Windows and the sound driver need a little more:

                            1.30         1.31
  Normal (stereo)          63,000       22,000
  Mono                     45,000       14,000
  Half sample rate         47,000       17,000
  Mono + Half rate         37,000       12,000

If the sound stutters, use the Options menu:
  Mono                 much faster, still full sample rate
  Half sample rate     faster, duller sound (nothing above 11 kHz)
                       (both together: fastest)
  Buffering > Long     helps when other programs keep the PC busy

Running Windows 3.1 in DOSBox? See RUNNING IN DOSBOX below.

If the sound card cannot play 16-bit or 44 kHz sound (e.g. an old
8-bit Sound Blaster), Flame MP3 Player switches to a format the card
accepts by itself; the display then shows what is really being played
(for example "> 22.0 kHz 8-bit").


INSTALLING
----------
Copy FLAME.EXE, FLSKIN.EXE and the SKINS directory into one directory
(for example C:\FLAME, so the skins are in C:\FLAME\SKINS) and add
FLAME.EXE to a Program Manager group (File > New > Program Item). Add
FLSKIN.EXE too if you like making skins.

To play MP3 files by double-clicking them in File Manager:
  File Manager > File > Associate, type MP3 as the extension and choose
  C:\FLAME\FLAME.EXE. Repeat for MP2 if you want.

Only one copy can run at a time (Windows 3.1 allows a single copy of a
program of this size). To add files while it is running, drag them onto
its window.


BUTTONS
-------
  |<  >  ||  []  >|       previous, play, pause, stop, next
  Shuffle / Repeat        right of the play buttons; pushed in = on
  Vol                     wave volume (if the sound card driver has one)
  Seek bar                drag it, or click either side to jump 30 s

Under the playlist:
  folder with +           add files to the playlist
  list sheet              open a playlist (.M3U)
  floppy disk             save the playlist (.M3U)
  dustbin (right corner)  clear the whole playlist (asks first)


THE PLAYLIST
------------
  Double-click a song     play it
  Click                   select one song
  Ctrl+click              add a song to the selection, or take it out
  Shift+click             select all songs from the last click to here
  Shift+Up / Shift+Down   extend the selection with the keyboard
  Del                     remove all selected songs
  Alt+Up / Alt+Down       move the selected songs up or down one place
  Drag with the mouse     move the selected songs: press the button on a
                          selected song, drag, and let go where a line
                          shows the new place (drag above or below the
                          list to scroll)
  Drag and drop           drag files, or whole directories, from File
                          Manager onto the window to add them

File menu: Open files (new playlist), Add files, Open / Save playlist,
Edit tags, Remove selected songs, Move up / down, Select all, Sort by name, Clear
playlist.

Right-click a song for a small menu: Play, Edit tags, Move up/down,
Remove.


EDITING TAGS
------------
Select one or more songs and press Ctrl+T (or right-click > Edit tags,
or File > Edit tags).

One song: change Title, Artist, Album, Year, Track, Genre or Comment.
The window also shows the file's format and which tags it has.

Several songs (for example a whole album): only the fields with a tick
are written, to all selected songs; the others stay as they are in each
song. Typing in a field ticks its box. Fields that differ between the
songs start empty. "Number tracks 1, 2, 3..." gives the songs track
numbers in playlist order.

How the tags are saved:
  * An ID3v2 tag (version 2.3, which nearly every player reads, or 2.4
    if the file already has a 2.4 tag). Letters outside plain English
    are saved as Unicode, so Polish or Russian names show correctly in
    modern players too.
  * Everything else in the old tag is kept: cover pictures, lyrics and
    any fields this window does not show. Fields you do not change are
    not touched.
  * "ID3v1 tag too" also writes the small old-style tag at the end of
    the file (30 letters per field) for very old players. Without the
    tick, an old ID3v1 tag is removed, so old players do not show
    outdated names. The choice is remembered.
  * Usually the tag fits in its old place and saving is instant. If it
    does not, the song is copied to a temporary file (FLMTMP$$.MP3) in
    the same directory, which then replaces the original - so there must
    be enough free space on that disk for one more copy of the song.
  * Read-only songs (files copied from a CD usually are): the player
    asks once whether to change them anyway. If you say Yes, it removes
    the read-only mark, saves the tags and puts the mark back, so the
    songs stay read-only. With several songs, No saves only the songs
    that are not read-only.
  * If the song is playing, it stops for a moment while it is saved and
    then carries on from the same place.


SKINS
-----
A skin gives the player its own colours. Options > Skin lists them:

  Windows colours     the player uses the colours chosen in Control
                      Panel > Color, and changes with them at once.
                      This is how the player starts.
  Amber               dark yellow, with an amber display
  Ember               dark red window, light grey buttons
  Fire                black and dark red, yellow writing
  Late Night Radio    navy blue with a cyan display

The player remembers the skin you chose. Title bars, menus and the
arrows and slider of the bars always keep the Control Panel colours
(Windows 3.1 draws those itself).

Options > Skin > Manage skins... shows all skins:
  Use       switch to the skin
  Edit...   change its colours in the Flame Skin Editor
  New...    make a new skin (starts as a copy of the current one)
  Copy...   copy a skin under a new name ("Windows colours" copies the
            Control Panel colours you have right now)
  Rename... give a skin another name
  Delete    delete the skin file (asks first)
"Windows colours" is built in and cannot be changed or deleted.

Skins are small text files (*.SKN) in the SKINS directory next to
FLAME.EXE. You can give them to friends: copy the .SKN file into their
SKINS directory.


THE SKIN EDITOR (FLSKIN.EXE)
----------------------------
Start FLSKIN.EXE, or use Edit... in Manage skins. On the left is a
picture of the player: click any part of it (the display, the time, a
button, the playlist, the selected song...) or pick the part from the
list on the right.

  Change colour...       opens the Windows Color window. The 16 basic
                         VGA colours are under Custom colors; "Define
                         Custom Colors >>" gives any colour you like.
                         Double-clicking a part does the same.
  Use Windows colour     this part follows Control Panel again
  Show as on a 16-colour screen
                         shows how the skin looks on a standard VGA
                         screen (16 colours)
  Save                   saves the skin (Ctrl+S)
  Apply to Flame         saves the skin and makes the player use it at
                         once (F5). If the player is not running, it
                         uses the skin the next time it starts.

File > Save as a new skin keeps your changes under a new name; Edit >
Rename skin gives the skin another name.

Colours and your screen:
  16 colours     (standard VGA) every colour shows as the nearest of
                 the 16 VGA colours. The editor tells you which one
                 ("On 16-colour screens: Dark yellow"). Skins made of
                 the 16 VGA colours look exactly the same everywhere.
  256 colours    the skin's own colours are shown exactly (the player
                 asks Windows for them).
  32K, 64K, 16M  colours are shown exactly.
The editor's status bar shows what your screen has.


RUNNING IN DOSBOX
-----------------
Flame MP3 Player works in Windows 3.1 inside DOSBox, but DOSBox imitates
an old PC in software, and its standard settings are often too slow or
set up for a different sound card. A program that plays fine in
VirtualBox (which uses your real processor) can stutter in DOSBox.

Change these lines in dosbox.conf:

  [cpu]
  core=dynamic        the fast way of imitating the processor; this
                      matters most
  cputype=auto        which instructions the processor knows (386, 486,
                      Pentium); "auto" knows them all
  cycles=max          speed: as fast as your computer can manage

  [sblaster]
  sbtype=sb16         a Creative Sound Blaster 16 (1992)
  sbbase=220          its usual factory settings: port 220,
  irq=7               interrupt 7,
  dma=1               DMA channel 1 for 8-bit sound
  hdma=5              and channel 5 for 16-bit sound

  [mixer]
  blocksize=2048      a bigger sound buffer: fewer clicks,
  prebuffer=50        slightly later sound

Windows must use the Sound Blaster 16 driver with the same port, IRQ
and DMA numbers (Control Panel > Drivers). With the older "Sound
Blaster 1.5" driver the card can only play 8-bit mono; Flame then
switches to a lower quality by itself and the display shows something
like "> 22.0 kHz 8-bit".

What "cycles" means
  cycles is how many instructions DOSBox runs per millisecond. With
  cycles=max it uses all of one core of your real processor, so the
  speed depends on your computer: roughly a Pentium of 100-200 MHz with
  core=normal, a fast Pentium or better with core=dynamic. Rough
  equivalents for fixed numbers (from DOSBox users' tests):

    cycles=fixed  3000     386SX-20 (DOSBox's normal speed for DOS games)
    cycles=fixed  7800     386DX-40
    cycles=fixed 12000     486DX-33
    cycles=fixed 25000     486DX2-66
    cycles=fixed 31500     Pentium 60
    cycles=fixed 77000     Pentium 100

  Flame 1.31 needs about 22,000 cycles for normal stereo (14,000 for
  Mono, 17,000 for Half sample rate, see REQUIREMENTS) plus about a
  third more for Windows and the sound driver: cycles=fixed 30000 is
  enough for normal stereo.

  To test how Flame runs on an old PC, set a fixed number (for example
  cycles=fixed 25000 for a 486DX2-66) and try the Options menu.
  Ctrl+F11 and Ctrl+F12 lower and raise the cycles while DOSBox runs.
  To find out what your computer manages, raise the cycles until the
  sound starts to stutter, or run a benchmark such as TopBench inside
  DOSBox.

If it still stutters with cycles=max and core=dynamic, speed is not the
problem: check the sound card settings and the Windows driver above,
and try a bigger blocksize. DOSBox-X, a version of DOSBox made with
Windows in mind, also runs Windows 3.1 better than plain DOSBox.


DEFAULT FOLDERS
---------------
Options > Default folders...:
  Music      Add files and File > Open files start in this folder
  Playlists  opening and saving playlists start in this folder
Browse... opens the usual file window: go into the folder you want and
click OK. Leave a box empty to start in the last folder used.


KEYS
----
  Space                   play / pause
  Enter                   play the selected song
  Left / Right            back / forward 5 seconds
  Ctrl+Left / Ctrl+Right  previous / next song
  Ctrl+O / Ctrl+A         open files / add files
  Ctrl+T                  edit the tags of the selected songs
  Z X C V B               previous, play, pause, stop, next
  F1                      key list

The playlist and all settings are saved in FLAME.INI in the Windows
directory and are back the next time you start the player.


TAG CHARACTERS
--------------
Song titles in ID3v2 tags are stored in Unicode. Windows 3.1 can only
show one code page, so pick yours in Options > Tag characters:
  Central European (1250)  Polish, Czech, Hungarian ... Windows
  Cyrillic (1251)          Russian, Ukrainian ... Windows
  Western (1252)           English, German, French ... Windows
The player guesses the right one the first time it runs. Letters your
code page does not have are written without accents (l for the Polish
l with stroke) and Cyrillic is written in Latin letters on a Western
Windows.


FLAME.INI EXTRAS
----------------
  [Settings]
  WaveDevice=-1      sound device number (-1 = default / wave mapper)
  Skin=              the skin file in use (empty = Windows colours)


LICENCE
-------
Flame MP3 Player is free software: you can use, copy and change it
under the terms of the GNU General Public License version 2 or later
(COPYING). The source code is in the FMP3S132.ZIP archive.

The MP3 decoder is libmad 0.15.1b, Copyright (C) 2000-2004 Underbit
Technologies, Inc., also under the GNU GPL.





XxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX






Flame MP3 Player 1.31 - MP3 player for Windows 3.1
==================================================

Flame MP3 Player plays MP3 files on Windows 3.1, including the "modern"
files that WinPlay3 refuses: variable bitrate (VBR) files and files that
start with an ID3v2 tag (title, artist, cover picture...).

(Versions 1.0 and 1.1 were called MPlay16.)


WHAT IT PLAYS
-------------
  * MPEG-1, MPEG-2 and MPEG-2.5 audio, Layer I, II and III
    (.MP3, .MP2, .MP1, .MPA), 8 kHz to 48 kHz, mono or stereo
  * Constant and variable bitrate (Xing, Info, LAME and VBRI headers):
    correct playing time and seeking in VBR files
  * Tags: ID3v2.2, 2.3 and 2.4 (also with unsynchronisation, extended
    headers and big cover pictures), ID3v1, APE and Lyrics3 tags are
    skipped instead of being played as noise
  * Gapless playback: the silence LAME adds at the start and end of a
    file is removed
  * Damaged frames are skipped, playback carries on


REQUIREMENTS
------------
  * Windows 3.1 or 3.11 (standard or 386 enhanced mode)
  * A 386 processor or better (the decoder uses 386 instructions)
  * A sound card with a Windows wave driver (Control Panel > Drivers)

Decoding MP3 is hard work for old PCs. Version 1.31 does the busiest
parts of the decoding in 386 assembly language and needs about a third
of the processor time of 1.30. The sound is the same (at most one
step in 65,536 different, too small to hear).

Processor work for one second of 128 kbps stereo MP3, counted in
instructions (roughly DOSBox "cycles"), for the decoding alone;
Windows and the sound driver need a little more:

                                  
  Normal (stereo)          63,000       22,000
  Mono                     45,000       14,000
  Half sample rate         47,000       17,000
  Mono + Half rate         37,000       12,000

If the sound stutters, use the Options menu:
  Mono                 much faster, still full sample rate
  Half sample rate     faster, duller sound (nothing above 11 kHz)
                       (both together: fastest)
  Buffering > Long     helps when other programs keep the PC busy

In DOSBox, give it at least the number above plus about a third
(for example cycles=fixed 30000 for normal stereo), or simply use
cycles=max together with core=dynamic.

If the sound card cannot play 16-bit or 44 kHz sound (e.g. an old
8-bit Sound Blaster), Flame MP3 Player switches to a format the card
accepts by itself; the display then shows what is really being played
(for example "> 22.0 kHz 8-bit").


INSTALLING
----------
Copy FLAME.EXE, FLSKIN.EXE and the SKINS directory into one directory
(for example C:\FLAME, so the skins are in C:\FLAME\SKINS) and add
FLAME.EXE to a Program Manager group (File > New > Program Item). Add
FLSKIN.EXE too if you like making skins.

To play MP3 files by double-clicking them in File Manager:
  File Manager > File > Associate, type MP3 as the extension and choose
  C:\FLAME\FLAME.EXE. Repeat for MP2 if you want.

Only one copy can run at a time (Windows 3.1 allows a single copy of a
program of this size). To add files while it is running, drag them onto
its window.

Coming from MPlay16? The first time Flame MP3 Player starts, it copies
your settings and playlist from MPLAY16.INI. MPLAY16.EXE and
MPLAY16.INI can be deleted afterwards.


BUTTONS
-------
  |<  >  ||  []  >|       previous, play, pause, stop, next
  Shuffle / Repeat        right of the play buttons; pushed in = on
  Vol                     wave volume (if the sound card driver has one)
  Seek bar                drag it, or click either side to jump 30 s

Under the playlist:
  folder with +           add files to the playlist
  list sheet              open a playlist (.M3U)
  floppy disk             save the playlist (.M3U)
  dustbin (right corner)  clear the whole playlist (asks first)


THE PLAYLIST
------------
  Double-click a song     play it
  Click                   select one song
  Ctrl+click              add a song to the selection, or take it out
  Shift+click             select all songs from the last click to here
  Shift+Up / Shift+Down   extend the selection with the keyboard
  Del                     remove all selected songs
  Alt+Up / Alt+Down       move the selected songs up or down one place
  Drag with the mouse     move the selected songs: press the button on a
                          selected song, drag, and let go where a line
                          shows the new place (drag above or below the
                          list to scroll)
  Drag and drop           drag files, or whole directories, from File
                          Manager onto the window to add them

File menu: Open files (new playlist), Add files, Open / Save playlist,
Edit tags, Remove selected songs, Move up / down, Select all, Sort by name, Clear
playlist.

Right-click a song for a small menu: Play, Edit tags, Move up/down,
Remove.


EDITING TAGS
------------
Select one or more songs and press Ctrl+T (or right-click > Edit tags,
or File > Edit tags).

One song: change Title, Artist, Album, Year, Track, Genre or Comment.
The window also shows the file's format and which tags it has.

Several songs (for example a whole album): only the fields with a tick
are written, to all selected songs; the others stay as they are in each
song. Typing in a field ticks its box. Fields that differ between the
songs start empty. "Number tracks 1, 2, 3..." gives the songs track
numbers in playlist order.

How the tags are saved:
  * An ID3v2 tag (version 2.3, which nearly every player reads, or 2.4
    if the file already has a 2.4 tag). Letters outside plain English
    are saved as Unicode, so Polish or Russian names show correctly in
    modern players too.
  * Everything else in the old tag is kept: cover pictures, lyrics and
    any fields this window does not show. Fields you do not change are
    not touched.
  * "ID3v1 tag too" also writes the small old-style tag at the end of
    the file (30 letters per field) for very old players. Without the
    tick, an old ID3v1 tag is removed, so old players do not show
    outdated names. The choice is remembered.
  * Usually the tag fits in its old place and saving is instant. If it
    does not, the song is copied to a temporary file (FLMTMP$$.MP3) in
    the same directory, which then replaces the original - so there must
    be enough free space on that disk for one more copy of the song.
  * Read-only songs (files copied from a CD usually are): the player
    asks once whether to change them anyway. If you say Yes, it removes
    the read-only mark, saves the tags and puts the mark back, so the
    songs stay read-only. With several songs, No saves only the songs
    that are not read-only.
  * If the song is playing, it stops for a moment while it is saved and
    then carries on from the same place.


SKINS
-----
A skin gives the player its own colours. Options > Skin lists them:

  Windows colours     the player uses the colours chosen in Control
                      Panel > Color, and changes with them at once.
                      This is how the player starts.
  Amber               dark yellow, with an amber display
  Ember               dark red window, light grey buttons
  Fire                black and dark red, yellow writing
  Late Night Radio    navy blue with a cyan display

The player remembers the skin you chose. Title bars, menus and the
arrows and slider of the bars always keep the Control Panel colours
(Windows 3.1 draws those itself).

Options > Skin > Manage skins... shows all skins:
  Use       switch to the skin
  Edit...   change its colours in the Flame Skin Editor
  New...    make a new skin (starts as a copy of the current one)
  Copy...   copy a skin under a new name ("Windows colours" copies the
            Control Panel colours you have right now)
  Rename... give a skin another name
  Delete    delete the skin file (asks first)
"Windows colours" is built in and cannot be changed or deleted.

Skins are small text files (*.SKN) in the SKINS directory next to
FLAME.EXE. You can give them to friends: copy the .SKN file into their
SKINS directory.


THE SKIN EDITOR (FLSKIN.EXE)
----------------------------
Start FLSKIN.EXE, or use Edit... in Manage skins. On the left is a
picture of the player: click any part of it (the display, the time, a
button, the playlist, the selected song...) or pick the part from the
list on the right.

  Change colour...       opens the Windows Color window. The 16 basic
                         VGA colours are under Custom colors; "Define
                         Custom Colors >>" gives any colour you like.
                         Double-clicking a part does the same.
  Use Windows colour     this part follows Control Panel again
  Show as on a 16-colour screen
                         shows how the skin looks on a standard VGA
                         screen (16 colours)
  Save                   saves the skin (Ctrl+S)
  Apply to Flame         saves the skin and makes the player use it at
                         once (F5). If the player is not running, it
                         uses the skin the next time it starts.

File > Save as a new skin keeps your changes under a new name; Edit >
Rename skin gives the skin another name.

Colours and your screen:
  16 colours     (standard VGA) every colour shows as the nearest of
                 the 16 VGA colours. The editor tells you which one
                 ("On 16-colour screens: Dark yellow"). Skins made of
                 the 16 VGA colours look exactly the same everywhere.
  256 colours    the skin's own colours are shown exactly (the player
                 asks Windows for them).
  32K, 64K, 16M  colours are shown exactly.
The editor's status bar shows what your screen has.


DEFAULT FOLDERS
---------------
Options > Default folders...:
  Music      Add files and File > Open files start in this folder
  Playlists  opening and saving playlists start in this folder
Browse... opens the usual file window: go into the folder you want and
click OK. Leave a box empty to start in the last folder used.


KEYS
----
  Space                   play / pause
  Enter                   play the selected song
  Left / Right            back / forward 5 seconds
  Ctrl+Left / Ctrl+Right  previous / next song
  Ctrl+O / Ctrl+A         open files / add files
  Ctrl+T                  edit the tags of the selected songs
  Z X C V B               previous, play, pause, stop, next
  F1                      key list

The playlist and all settings are saved in FLAME.INI in the Windows
directory and are back the next time you start the player.


TAG CHARACTERS
--------------
Song titles in ID3v2 tags are stored in Unicode. Windows 3.1 can only
show one code page, so pick yours in Options > Tag characters:
  Central European (1250)  Polish, Czech, Hungarian ... Windows
  Cyrillic (1251)          Russian, Ukrainian ... Windows
  Western (1252)           English, German, French ... Windows
The player guesses the right one the first time it runs. Letters your
code page does not have are written without accents (l for the Polish
l with stroke) and Cyrillic is written in Latin letters on a Western
Windows.


FLAME.INI EXTRAS
----------------
  [Settings]
  WaveDevice=-1      sound device number (-1 = default / wave mapper)
  Skin=              the skin file in use (empty = Windows colours)


LICENCE
-------
Flame MP3 Player is free software: you can use, copy and change it
under the terms of the GNU General Public License version 2 or later
(COPYING). The source code is in the FMP3S131.ZIP archive.

The MP3 decoder is libmad 0.15.1b, Copyright (C) 2000-2004 Underbit
Technologies, Inc., also under the GNU GPL.




XxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX





Flame MP3 Player 1.21 - MP3 player for Windows 3.1
==================================================

Flame MP3 Player plays MP3 files on Windows 3.1, including the "modern"
files that WinPlay3 refuses: variable bitrate (VBR) files and files that
start with an ID3v2 tag (title, artist, cover picture...).

(Versions 1.0 and 1.1 were called MPlay16.)


WHAT IT PLAYS
-------------
  * MPEG-1, MPEG-2 and MPEG-2.5 audio, Layer I, II and III
    (.MP3, .MP2, .MP1, .MPA), 8 kHz to 48 kHz, mono or stereo
  * Constant and variable bitrate (Xing, Info, LAME and VBRI headers):
    correct playing time and seeking in VBR files
  * Tags: ID3v2.2, 2.3 and 2.4 (also with unsynchronisation, extended
    headers and big cover pictures), ID3v1, APE and Lyrics3 tags are
    skipped instead of being played as noise
  * Gapless playback: the silence LAME adds at the start and end of a
    file is removed
  * Damaged frames are skipped, playback carries on


REQUIREMENTS
------------
  * Windows 3.1 or 3.11 (standard or 386 enhanced mode)
  * A 386 processor or better (the decoder uses 386 instructions)
  * A sound card with a Windows wave driver (Control Panel > Drivers)

Decoding MP3 is hard work for old PCs. If the sound stutters, use the
Options menu:
  Mono                 faster, still full sample rate
  Half sample rate     faster, duller sound (both together: fastest)
  Buffering > Long     helps when other programs keep the PC busy

If the sound card cannot play 16-bit or 44 kHz sound (e.g. an old
8-bit Sound Blaster), Flame MP3 Player switches to a format the card
accepts by itself; the display then shows what is really being played
(for example "> 22.0 kHz 8-bit").


INSTALLING
----------
Copy FLAME.EXE into any directory (for example C:\FLAME) and add it to
a Program Manager group (File > New > Program Item).

To play MP3 files by double-clicking them in File Manager:
  File Manager > File > Associate, type MP3 as the extension and choose
  C:\FLAME\FLAME.EXE. Repeat for MP2 if you want.

Only one copy can run at a time (Windows 3.1 allows a single copy of a
program of this size). To add files while it is running, drag them onto
its window.

Coming from MPlay16? The first time Flame MP3 Player starts, it copies
your settings and playlist from MPLAY16.INI. MPLAY16.EXE and
MPLAY16.INI can be deleted afterwards.


BUTTONS
-------
  |<  >  ||  []  >|       previous, play, pause, stop, next
  Shuffle / Repeat        right of the play buttons; pushed in = on
  Vol                     wave volume (if the sound card driver has one)
  Seek bar                drag it, or click either side to jump 30 s

Under the playlist:
  folder with +           add files to the playlist
  list sheet              open a playlist (.M3U)
  floppy disk             save the playlist (.M3U)
  dustbin (right corner)  clear the whole playlist (asks first)


THE PLAYLIST
------------
  Double-click a song     play it
  Click                   select one song
  Ctrl+click              add a song to the selection, or take it out
  Shift+click             select all songs from the last click to here
  Shift+Up / Shift+Down   extend the selection with the keyboard
  Del                     remove all selected songs
  Alt+Up / Alt+Down       move the selected songs up or down one place
  Drag with the mouse     move the selected songs: press the button on a
                          selected song, drag, and let go where a line
                          shows the new place (drag above or below the
                          list to scroll)
  Drag and drop           drag files, or whole directories, from File
                          Manager onto the window to add them

File menu: Open files (new playlist), Add files, Open / Save playlist,
Edit tags, Remove selected songs, Move up / down, Select all, Sort by name, Clear
playlist.

Right-click a song for a small menu: Play, Edit tags, Move up/down,
Remove.


EDITING TAGS
------------
Select one or more songs and press Ctrl+T (or right-click > Edit tags,
or File > Edit tags).

One song: change Title, Artist, Album, Year, Track, Genre or Comment.
The window also shows the file's format and which tags it has.

Several songs (for example a whole album): only the fields with a tick
are written, to all selected songs; the others stay as they are in each
song. Typing in a field ticks its box. Fields that differ between the
songs start empty. "Number tracks 1, 2, 3..." gives the songs track
numbers in playlist order.

How the tags are saved:
  * An ID3v2 tag (version 2.3, which nearly every player reads, or 2.4
    if the file already has a 2.4 tag). Letters outside plain English
    are saved as Unicode, so Polish or Russian names show correctly in
    modern players too.
  * Everything else in the old tag is kept: cover pictures, lyrics and
    any fields this window does not show. Fields you do not change are
    not touched.
  * "ID3v1 tag too" also writes the small old-style tag at the end of
    the file (30 letters per field) for very old players. Without the
    tick, an old ID3v1 tag is removed, so old players do not show
    outdated names. The choice is remembered.
  * Usually the tag fits in its old place and saving is instant. If it
    does not, the song is copied to a temporary file (FLMTMP$$.MP3) in
    the same directory, which then replaces the original - so there must
    be enough free space on that disk for one more copy of the song.
  * Read-only files cannot be changed (File Manager > File > Properties).
  * If the song is playing, it stops for a moment while it is saved and
    then carries on from the same place.


DEFAULT FOLDERS
---------------
Options > Default folders...:
  Music      Add files and File > Open files start in this folder
  Playlists  opening and saving playlists start in this folder
Browse... opens the usual file window: go into the folder you want and
click OK. Leave a box empty to start in the last folder used.


KEYS
----
  Space                   play / pause
  Enter                   play the selected song
  Left / Right            back / forward 5 seconds
  Ctrl+Left / Ctrl+Right  previous / next song
  Ctrl+O / Ctrl+A         open files / add files
  Ctrl+T                  edit the tags of the selected songs
  Z X C V B               previous, play, pause, stop, next
  F1                      key list

The playlist and all settings are saved in FLAME.INI in the Windows
directory and are back the next time you start the player.


TAG CHARACTERS
--------------
Song titles in ID3v2 tags are stored in Unicode. Windows 3.1 can only
show one code page, so pick yours in Options > Tag characters:
  Central European (1250)  Polish, Czech, Hungarian ... Windows
  Cyrillic (1251)          Russian, Ukrainian ... Windows
  Western (1252)           English, German, French ... Windows
The player guesses the right one the first time it runs. Letters your
code page does not have are written without accents (l for the Polish
l with stroke) and Cyrillic is written in Latin letters on a Western
Windows.


FLAME.INI EXTRAS
----------------
  [Settings]
  WaveDevice=-1      sound device number (-1 = default / wave mapper)


LICENCE
-------
Flame MP3 Player is free software: you can use, copy and change it
under the terms of the GNU General Public License version 2 or later
(COPYING). The source code is in the FMP3S121.ZIP archive.

The MP3 decoder is libmad 0.15.1b, Copyright (C) 2000-2004 Underbit
Technologies, Inc., also under the GNU GPL.
