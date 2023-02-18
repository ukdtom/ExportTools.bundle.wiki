## The ExportTools 4 Plex plugin is NO longer in development. Please try WebTools-NG, a standalone program that runs on any PC/Laptop. Visit the [WebTools-NG](https://github.com/WebTools-NG/WebTools-NG/wiki) Wiki for full details.

### This site remains as a legacy only!

***

# TV Series Export Levels

Here are the fields that will be exported for a TV Series:

### Level 1
* TV Show ID
* Series Title
* Episode Sort Title
* Episode Title
* Year
* Season
* Episode
* Content Rating
* Summary
* Rating
* User Rating

### Level 2
All of the above, plus:

* Studio
* Originally Aired
* Directors
* Writers
* Duration
* Added
* Updated
* Thumbs uri
* Collection
* Locked Fields
* View Count

### Level 3
All of the above, plus:

* Media Video Resolution
* Media Video Duration
* Media Video Bitrate
* Media Video Width
* Media Video Height
* Media Video Aspect Ratio
* Media Video Audio Channels
* Media Video Audio Codec
* Media Video Video Codec
* Media Video Container
* Media Video FrameRate
* Media Video Profile
* Media Video Title

### Level 4
**Note**: With the word Part we mean the actual media files

All of the above, plus:

* Intro Start
* Intro Stop
* MetaDb link (Supports TheTVDb, TheMovieDB, AniDB)
* Part File Combined
* Part File
* Part File Path
* Part Duration
* Part Size
* Part Size as Bytes
* Part Container
* Part Video Profile
* Part Optimized for Streaming
* Part Indexed (has a bif file been generated)
* Extras
* Accessible
* Exists
* Part Deep Analysis Version
* Required Bandwidths

### Level 5
All of the above, plus:

* Video Stream Title
* Video Stream Default
* Video Stream Codec
* Video Stream Index
* Video Stream Bitrate
* Video Stream Language
* Video Stream Language Code
* Video Stream Bit Depth
* Video Stream Cabac
* Video Stream Chroma Sub Sampling
* Video Stream Codec ID
* Video Stream Color Range
* Video Stream Color Space
* Video Stream Color Primaries
* Video Stream Color Trc
* Video Stream Duration
* Video Stream Frame Rate
* Video Stream Frame Rate Mode
* Video Stream Has Scaling Matrix
* Video Stream Height
* Video Stream Width
* Video Stream Level
* Video Stream Pixel Format
* Video Stream Profile
* Video Stream Ref Frames
* Video Stream Scan Type
* Video Stream Required Bandwidths

### Level 6
All of the above, plus:

* Audio Stream Title
* Audio Stream Display Title
* Audio Stream Selected
* Audio Stream Default
* Audio Stream Codec
* Audio Stream Index
* Audio Stream Channels
* Audio Stream Bitrate
* Audio Stream Language
* Audio Stream Language Code
* Audio Stream Audio Channel Layout
* Audio Stream Bit Depth
* Audio Stream Bitrate Mode
* Audio Stream Codec ID
* Audio Stream Duration
* Audio Stream Profile
* Audio Stream Sampling Rate
* Audio Stream Required Bandwidths
* Subtitle Stream Codec
* Subtitle Stream Forced
* Subtitle Stream Index
* Subtitle Stream Language
* Subtitle Stream Language Code
* Subtitle Stream Codec ID
* Subtitle Stream Format
* Subtitle Stream Title
* Subtitle Stream Selected
* Subtitle Stream Required Bandwidths

### Level 666
All of the above, plus:

* PMS Export Path       (Where subtitles etc are stored)

### Show Only 1    (Here we export only show info, and not episode info, and as such, much faster)
* Media ID
* Title
* Sort Title
* Original Title
* Summary
* Originally Aired
* Year
* Rating
* Content Rating
* Studio
* Poster url
* Amount of Episodes
* Amount of Seasons
* User Rating
* Added
* Updated

### Show Only 2    (All of Show 1, as well as fields below)
* Directors
* Writers
* Roles
* Genres

### Show Only 3    (All of Show 1 + 2, as well as fields below)
* Location
* MetaDB Link
* Labels
* Collections
* Delete Item Watched after days
* PMS Metadata Path

### PlayCount 1 (Req. PMS V1.15 or above)
* Media ID
* Series Title
* Episode Title
* Season
* Episode
* Total Playcount (For all users!)
* Added
* File Path

***

[[Home|Home]] | [[Back|Movie-Export-Level]] | [[Next|Audio-Export-Level]]
