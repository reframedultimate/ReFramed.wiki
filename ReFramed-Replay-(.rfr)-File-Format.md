# ReFramed Replay (.rfr) file format specification

ReFramed replay files are not to be confused with Smash Ultimate replays -- they are two completely different things. Smash Ultimate replays only contain the controller inputs, which means in order to extract anything useful, you have to re-simulate the game with those inputs. This is of course not possible without owning the game.

## Header and Chunk Table

ReFramed replay files are quite simple at the top level. There is a magic number at the beginning, followed by a table containing "chunk offsets", followed by the data of those chunks. Chunks are binary blobs of data. Structuring the file this way solves a number of performance issues. For example, when the app loads the list of replays, it is only interested in metadata. With this structure it's easy to locate the metadata chunk and parse that, while skipping all other parts of the file.

Note that all types larger than 1 byte in length are little endian.

The header of the file is 5 bytes and contains the following information:

 Offset |  Type   | Description
:------:|:-------:|:----------------------------------
 0x00   | char[4] | Magic string "RFR1"
 0x04   | u8      | Number of entries in chunk table
 0x05   | -       | Start of chunk table

The chunk table follows immediately after, where each entry contains 3x 4 byte values:

 Offset |  Type   | Description
:------:|:-------:|:----------------------------------
 0x00   | char[4] | Chunk type
 0x04   | u32     | Chunk offset
 0x08   | u32     | Chunk size

The chunk type is a 4 character string (NOT null-terminated, use memcmp()) describing the type of data expected in the chunk. Strings supported by ReFramed are:

 Chunk Type | Description
:-----------|----------------------------------------------------------------------
 "MAPI"     | Mapping information. Information on which stage/fighter IDs map to which names
 "META"     | Metadata. Information such as player names/tags, datetime, sponsors, etc.
 "FDAT"     | Frame data
 "VIDM"     | Video metadata. Contains the associated video filename.
 "VIDE"     | The video file, if it was embedded.

The chunk offset is an absolute offset from the beginning of the file (in bytes). The size of the chunk is also specified in bytes.

