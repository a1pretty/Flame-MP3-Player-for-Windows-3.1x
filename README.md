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
