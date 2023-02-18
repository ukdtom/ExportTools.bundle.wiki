## The ExportTools 4 Plex plugin is NO longer in development. Please try WebTools-NG, a standalone program that runs on any PC/Laptop. Visit the [WebTools-NG](https://github.com/WebTools-NG/WebTools-NG/wiki) Wiki for full details.

### This site remains as a legacy only!

***

# Movie Export Levels

Here are the fields that will be exported for a movie:

### Level 1
* Media ID
* Title
* Sort title
* Studio
* Content Rating
* Year
* Rating
* Summary
* Genres

### Level 2
All of the above, plus:

* View Count
* Last Viewed at
* Tagline
* Release Date
* Writers
* Country
* Duration
* Directors
* Roles
* Audience Rating
* User Rating

Note with above, that Writers, Directors and Roles are limited to 3 items each
For full list, use a higher level

### Level 3
All of the above, plus:

* Labels
* Locked Fields
* Extras
* Extras-behindthescenes
* Extras-deleted
* Extras-featurette
* Extras-interview
* Extras-scene
* Extras-short
* Extras-trailer
* Collections
* Original Title
* Added
* Updated
* Audio Languages
* Audio Title
* Subtitle Languages
* Subtitle Title
* Subtitle Codec
* Subtitle Forced
* Accessible
* Exists
* Metadb link (Supports IMDB, TheMovieDB, Data18) (Note: Legacy after PMS V1.20.1.3213 if new Plex Agent is used) (Legacy Plex Agent)
* IMDB ID (New Plex Agent)
* IMDB Link (New Plex Agent)
* TMDB ID (New Plex Agent)
* TMDB Link (New Plex Agent)
* Thumbs URI
* Arts URI
* Chapter Source (Can be either N/A, agent, media, mixed depending on where the info was fetched from)
* Chapter Title
* Chapter Count

### Level 4
All of the above, plus:

* Video Resolution
* Bitrate
* Width
* Height
* Aspect Ratio
* Audio Channels
* Audio Codec
* Video Codec
* Container
* Video FrameRate

### Level 5
**Note**: With the word `Part` we mean the actual media files

All of the above, plus:

* Part File Combined
* Part File
* Part File Path
* Part Size
* Part Size as Bytes
* Part Indexed (Has a bif file been generated)
* Part Duration
* Part Container
* Part Optimized for Streaming
* Part Deep Analysis Version
* Required Bandwidths 

### Level 6
All of the above, plus:

* Video Stream Title
* Video Stream Default
* Video Stream Index
* Video Stream Pixel Format
* Video Stream Profile
* Video Stream Ref Frames
* Video Stream Scan Type
* Video Stream Stream Identifier
* Video Stream Width
* Video Stream Pixel Aspect Ratio
* Video Stream Height
* Video Stream Has Scaling Matrix
* Video Stream Frame Rate Mode
* Video Stream Frame Rate
* Video Stream Codec
* Video Stream Codec ID
* Video Stream Chroma Sub Sampling
* Video Stream Color Primaries
* Video Stream Color Range
* Video Stream Color Space
* Video Stream Color Trc
* Video Stream Cabac
* Video Stream Anamorphic
* Video Stream Language Code
* Video Stream Language
* Video Stream Bitrate
* Video Stream Bit Depth
* Video Stream Duration
* Video Stream Required Bandwidths
* Video Stream Level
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

* PMS Media Path (Where subtitles, bif files (Index), etc. are stored) This is a costly level as it requires an additional call for every movie.
* PMS Metadata Path

***

Special levels are stand-alones, that do not include previous levels

***

### Special Level 1
* Title
* Year
* Release date
* Audio Language

### Special Level 2
* Title
* Audio Stream Language
* Audio Title
* Container
* Part File
* Audio Stream Index
* Audio Stream Language Code

### Special Level 3
* Media ID
* Rating
* Title
* Year
* Genres
* Country
* Directors
* Summary
* Subtitle Languages
* Subtitle Codec
* Subtitle Forced
* Video Resolution
* Bitrate
* Audio Codec
* Video Codec
* Container
* MetaDB Link

### PlayCount 1 (Req. PMS V1.15 or above)
* Media ID
* Title
* Total Playcount (For all users!)
* Added
* File Path

***

[[Home|Home]] | [[Back|Configuration]] | [[Next|TV-Series-Export-Level]]