[Wiki Home](Home)

<span id="blurb" style="color:#4559bf;">_A song list is a playlist with
songs selected and ordered by the DJ._</span>



### Manage : Edit Song Lists

In all cases, the song list is automatically saved.

#### Side-by-Side View

This is the default layout.  The left side of the window has the song
list, and the right side has the song selection.  Due to the side by
side layout, less information can be displayed about each song.  The
columns displayed can be changed in
[Display&nbsp;Settings](Configuration-Display%20Settings) using the
_Side&#8209;by&#8209;Side&nbsp;Song&nbsp;List_ and
_Side&#8209;by&#8209;Side&nbsp;Song&nbsp;Selection_ selections.

The left arrow
button&nbsp;( [[/images/LeftButton-B.png|Left&nbsp;Arrow]] )
in-between the two listings will add the current song selection to the
song list.  Multiple songs may be selected in the song selection list
by holding down the _Control_ key when clicking on each song.

 [[/images/en/Management/sl-side-by-side-C.png|sl-side-by-side]] 

#### Song List Editor

 [[/images/en/Management/sl-options-menu-C.png|sl-options-menu]] 

An alternate layout is available by turning off the
_Side&#8209;by&#8209;Side&nbsp;View_ in the __Options__ menu.  The
song list and the song selection are displayed in separate tabs.  This
layout allows more information about each song to be displayed. The
columns displayed can be changed in
[Display&nbsp;Settings](Configuration-Display%20Settings) using the
_Song&nbsp;List_ and _Song%20Selection_ selections.

In the song selection tab, select the songs to add to the song list.
Multiple songs may be selected in the song selection list by holding
down the _Control_ key when clicking on each song.  Use the _Select_
button at the top of the listing to add the songs to the song list.

 [[/images/en/Management/sl-standard-D.png|sl-standard]] 

#### Naming the Song List

 [[/images/en/Management/sl-name-entry-B.png|sl-name-entry]] 

At the top of the song list, there is an entry box with the song list
name.  This defaults to _New&nbsp;Song&nbsp;List_.  Click in the entry
box and change the name of the song list.

On all platforms, the slash&nbsp;**/** and backslash&nbsp;**\\** characters
are not allowed in song list names.

On Windows, the following characters are not allowed in song list names:
__&nbsp;*&nbsp;'&nbsp;"&nbsp;:&nbsp;|&nbsp;&lt;&nbsp;&gt;&nbsp;^&nbsp;__

If you forget to change the name, the song list will be saved as
_New&nbsp;Song&nbsp;List_.  To rename it afterwards, simply select
__Edit&nbsp;/&nbsp;Load__ from the menu.  Select
_New&nbsp;Song&nbsp;List_, then enter the new name of the song list.

#### Song Selection Indicators

The song selection listing will display a mark before each song that
is already in the song list.  (See the
_Side&#8209;by&#8209;Side&nbsp;View_ image above).

#### Filtering the Song Selection

The song selection list can be filtered so that you can find the dance
and type of song easily.

 [[/images/en/Management/sl-filter-button-B.png|sl-filter-button]] 

Use the filter button&nbsp;(![Filter
Songs](https://ballroomdj4.sourceforge.io/wikiimg/FilterSongsButton-A.png))
to display the filter dialog.  In this dialog, select the filters you
want activated and select __Apply__.  The song selection listing will
be updated.  The filter dialog will stay open so it can be used again.
The filters displayed can be adjusted in
[Configuration&nbsp;/&nbsp;Dialogs](Configuration-Dialogs).

 [[/images/en/Management/sl-filter-dialog-A.png|sl-filter-dialog]] 

Note that the _Dance&nbsp;Rating_ filter will select any songs that
have the selected rating __or better__.

Above the song selection listing, the dance drop-down may be used to
quickly change which dance is displayed in the song selection listing.
Any other filters that have been selected in the filter dialog remain
active.  Use the __Reset__ button in the filter dialog to clear all song
selection filters.

#### Modifying the Song List

At the top of the song list, the move-to-top button
( [[/images/MoveToTopButton-B.png|move-to-top]] )
will move the currently selected song to the top.  The move up and
move down buttons
( [[/images/UpButton-B.png|move-up]] ,
 [[/images/DownButton-B.png|move-down]] )
will move the song up and down.  The remove button
( [[/images/RemoveSongButton-B.png|remove]] )
will remove the selection from the song list.

#### Reviewing a Song

While in the song list or the song selection, select the play button
( [[/images/PlayButton-A.png|Play]] )
above the listing to play the currently selected song.

Note that the play/pause button in the player section will not play
the selected song, it is only used for song currently in the player.

#### Editing a Song

While in the song list or the song selection, select the edit button
( [[/images/EditButton-B.png|edit]] )
to edit a song.  This will open the
[Song&nbsp;Editor](Management-Song%20Editor) with the currently
selected song.  Be sure to use the __Save__ button while in the song
editor.

#### Statistics

The _Statistics_ tab displays information about the song list.  The
number of songs, the total time, and a breakdown of how many songs for
each dance is displayed.

 [[/images/en/Management/sl-statistics-B.png|sl-statistics-B]] 

#### Edit Menu

__Edit&nbsp;/&nbsp;Load__ will open a dialog to select an existing
song list.  Select a song list and then the __Select__ button to load
it. Any current song list will be saved first.

__Edit&nbsp;/&nbsp;Start&nbsp;New&nbsp;Song&nbsp;List__ will clean out
any loaded song list and reset the name to _New&nbsp;Song&nbsp;List_.

__Edit&nbsp;/&nbsp;Create&nbsp;Copy__ will create a copy of the
currently loaded song list and create a new name with _Copy&nbsp;of_
prefixed to the old name.

__Edit&nbsp;/&nbsp;Delete__ will delete the currently loaded song list
from your storage device and start a new song list.  If the song list
being deleted is a podcast, all podcast episodes will be removed from
the database.

 [[/images/en/Management/sl-edit-menu-B.png|sl-edit-menu-A]] 

#### Actions Menu

__Actions&nbsp;/&nbsp;Mix__ will use BDJ4's automatic dance
and song selection process to mix the songs in the song list into a
new order. Select the songs to be played and add them the song list
without regards to order. Then select __Actions&nbsp;/&nbsp;Mix__ from
the menu.  Review the song list to make sure the ordering is to your
satisfaction.

__Actions&nbsp;/&nbsp;Swap__ will swap the previously selected song
with the currently selected song.  The previously selected song has
its sequence number highlighted.

 [[/images/en/Management/sl-swap-A.png|sl-swap]] 

__Actions&nbsp;/&nbsp;Truncate__ will truncate the song list
starting from the currently selected song.

__Actions&nbsp;/&nbsp;Create&nbsp;from&nbsp;Playlist__ creates
a song list using an automatic or sequenced playlist.  In the dialog,
select the playlist from which to build a new song list.  Adjust the
time limit (HH:MM) to set how many hours and minutes of songs will be
played.

 [[/images/en/Management/sl-actions-menu-C.png|sl-actions-menu]] 

#### Export Menu

__Export&nbsp;/&nbsp;Export&nbsp;Playlist__
creates an M3U, JSPF or XSPF playlist file that can be used in other players.

__Export&nbsp;/&nbsp;Export&nbsp;for&nbsp;BDJ4__ creates a
folder with songs and database that can be imported into another
instance of BDJ4.

 [[/images/en/Management/sl-export-menu-D.png|sl-export-menu]] 

#### Import Menu

__Import&nbsp;/&nbsp;Import&nbsp;Playlist__ imports local (M3U, JSPF,
XSFP) or remote playlists.

__Import&nbsp;/&nbsp;Import&nbsp;from&nbsp;BDJ4__ imports a
song list and songs from a folder created with
__Export&nbsp;/&nbsp;Export&nbsp;for&nbsp;BDJ4__.

__Import&nbsp;/&nbsp;Import&nbsp;from&nbsp;iTunes__ imports a
playlist from iTunes.

 [[/images/en/Management/sl-import-menu-E.png|sl-import-menu]] 

[Wiki Home](Home)
<br>_(Updated 2025-06-19 10:23:49; BDJ4 version 4.15.1)_
