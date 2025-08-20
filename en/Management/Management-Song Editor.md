[Wiki Home](Home)

<span id="blurb" style="color:#4559bf;">_The song editor is used to update
song information and to adjust playback settings for the song._</span>



### Manage : Song Editor

#### Display Columns

The fields displayed in the song editor can be set in
[Display&nbsp;Settings](Configuration-Display%20Settings). Up to
three display columns may be configured. A full list of fields is at
the bottom of this wiki page.

 [[/images/en/Management/se-C.png|se]] 

#### Traversing the Song Listing

The song editor works in conjunction with the music manager The
__First__, __Next__ and __Previous__ buttons traverse the songs
selected in the music manager.
<br>__References:__
<br>[Management / Music Manager](Management-Music%20Manager)

When a song is selected in
[Edit&nbsp;Song&nbsp;Lists](Management-Edit%20Song%20Lists), or the
edit button is used, the __Next__ and __Previous__ buttons will
traverse the songs in the song list.

When a song is selected in the song selection tab, or the edit button
is used in the song selection tab, the song editor will traverse the
songs in the song selection.

If you have a listing loaded in the music manager, multiple songs may
be selected (using control-click or shift-click).  When multiple songs
are selected in the music manager, the song editor will traverse only
the selected songs, and not the entire listing.

#### File Display

 [[/images/en/Management/se-file-disp-A.png|se-file-disp]] 

If the audio file has a MusicBrainz recording ID tag set, the
MusicBrainz logo will be displayed.

The filename is displayed.  The music folder set in
[Configure&nbsp;/&nbsp;General](Configuration-General) is not
displayed as part of the filename. The copy button
( [[/images/CopyButton-C.png|copy]] )
may be used to copy the full filename to the clipboard.

#### Change Bars

When a field in the song editor is modified, a green bar is displayed
before the field's label.

 [[/images/en/Management/se-change-bar-A.png|se-change-bar]] 

#### Saving the Changes

The changes made in the song editor are not automatically saved.  Use
the __Save__ button in the upper right to save the changes.

If you want to reset the changes you have made, simply use __Next__ or
__Previous__ to switch to a different song, then switch back.

#### Actions Menu

 [[/images/en/Management/se-actions-C.png|se-actions]] 

__MPM__ (or __BPM__) starts the BPM/MPM Counter.

__Actions&nbsp;/&nbsp;Copy&nbsp;Audio&nbsp;Tags__ starts a dialog to
copy the audio tags from one audio file to another.

__Actions&nbsp;/&nbsp;Write&nbsp;Audio&nbsp;Tags__ forces the audio
tags to be written to the audio file.

__Actions&nbsp;/&nbsp;Edit&nbsp;All__ starts the batch edit
process.
<br>
See: [Subjects&nbsp;/&nbsp;Batch&nbsp;Editing](Subjects-Batch%20Editing)

__Actions&nbsp;/&nbsp;Apply&nbsp;Edit&nbsp;All__ finalizes the
batch edit process. The changes made to the current song will be made
to the rest of the selected songs.

__Actions&nbsp;/&nbsp;Cancel&nbsp;Edit&nbsp;All__ cancels the
batch edit process. The changes made to the current song will be
reverted.

__Actions&nbsp;/&nbsp;Trim&nbsp;Silence__ processes the audio file and
if there is silence at the beginning or end of the song, sets the song
start and song end.  The changes must be saved.

#### Using the BPM Counter

Before using the BPM Counter, the BPM setting should be added to the
song editor using
[Display&nbsp;Settings](Configuration-Display%20Settings).

After selecting the song to edit in the song editor, use the __Play__
button to play the song.  Then select the __MPM__ (or __BPM__) menu
selection in the __Actions__ menu.  The BPM Counter will start.

<!-- this image is re-used: see subjects/bpm-mpm -->

 [[/images/en/Management/se-bpm-counter-C.png|se-bpm-counter]] 

Click in the blue box in time with the beat.  Once the BPM has
stabilized, select the __Save__ button.  To reset the count, select
the __Reset__ button.

 [[/images/en/Management/se-bpm-saved-A.png|se-bpm-saved]] 

Be sure to save the changes to the song.  The BPM is not automatically
saved.

#### Song Editor Fields

The complete list of fields that can be edited or displayed in the
song editor is:

 Field|Tag Type|Display|Notes
 -----|--------|-------|-----
 Album Artist|Audio||
 Album Artist Sort Order|Audio||
 Album|Audio||
 Album Sort Order|Audio||
 Artist|Audio||
 Artist Sort Order|Audio||
 BPM/MPM|Audio||[Subjects&nbsp;/&nbsp;BPM&nbsp;&amp;&nbsp;MPM](Subjects-BPM-MPM)
 Comment|Audio||
 Composer|Audio||
 Composer Sort Order|Audio||
 Conductor|Audio||
 Dance|BDJ4||[Configuration&nbsp;/&nbsp;Edit&nbsp;Dances](Configuration-Edit%20Dances)
 Dance Level|BDJ4||[Configuration&nbsp;/&nbsp;Edit&nbsp;Levels](Configuration-Edit%20Levels)
 Dance Rating|BDJ4||[Configuration&nbsp;/&nbsp;Edit&nbsp;Ratings](Configuration-Edit%20Ratings)
 Date|Audio||
 Date Added|-|Display Only|
 Disc|Audio||
 Duration|-|Display Only|
 Favorite|BDJ4||[Subjects&nbsp;/&nbsp;Favorites](Subjects-Favorites)
 Genre|Audio||[Configuration&nbsp;/&nbsp;Edit&nbsp;Genres](Configuration-Edit%20Genres)
 Grouping|Audio||
 Keyword|BDJ4||[Subjects&nbsp;/&nbsp;Keyword](Subjects-Keyword)<br>[Subjects&nbsp;/&nbsp;Song&nbsp;Selection](Subjects-Song%20Selection)<br>[Management&nbsp;/&nbsp;Playlist%20Management](Management-Playlist%20Management)
 Marquee Display|BDJ4||[How&nbsp;To&nbsp;/&nbsp;Line&nbsp;Dances](HowTo-Linedance)
 Movement|Audio||Classical Music: Movement Name<br>[Subjects&nbsp;/&nbsp;Classical%20Music](Subjects-Classical)
 Movement Count|Audio||
 Movement Number|Audio||
 No Play Time Limit|BDJ4||Overrides the music queue, playlist, and
per-dance maximum play time.
 Notes|BDJ4||Separated from _Comment_ so that existing audio file comments would not be changed
 Prevent Rename|-||[Subjects&nbsp;/&nbsp;Organizing&nbsp;Music](Subjects-Organizing%20Music)
 Song End|BDJ4||[Subjects&nbsp;/&nbsp;Playback&nbsp;Controls](Subjects-Playback%20Controls)
 Song Start|BDJ4||[Subjects&nbsp;/&nbsp;Playback&nbsp;Controls](Subjects-Playback%20Controls)
 Speed Adjustment|BDJ4||[Subjects&nbsp;/&nbsp;Playback&nbsp;Controls](Subjects-Playback%20Controls)
 Status|BDJ4||[Configuration&nbsp;/&nbsp;Edit&nbsp;Status](Configuration-Edit%20Status)
 Tags|Audio||[Management&nbsp;/&nbsp;/Playlist&nbsp;Management](Management-Playlist%20Management)
 Title|Audio||
 Title Sort Order|Audio||
 Total Discs|Audio||
 Total Tracks|Audio||
 Track|Audio||
 Volume Adjustment|BDJ4||[Subjects&nbsp;/&nbsp;Playback&nbsp;Controls](Subjects-Playback%20Controls)
 Work|Audio||Classical Music: The work name<br>[Subjects&nbsp;/&nbsp;Classical%20Music](Subjects-Classical)

Other fields that can be displayed in BDJ4:

 Field|Tag Type|Display|Notes
 -----|--------|-------|-----
 Score|-|Display Only|Audio Identification: Score for the audio identification
 Source|-|Display Only|Audio Identification: The source of the audio identification

[Wiki Home](Home)
<br>_(Updated 2025-06-19 10:34:29; BDJ4 version 4.15.1)_
