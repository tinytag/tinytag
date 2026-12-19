<!--
  SPDX-FileCopyrightText: 2016-2026 tinytag Contributors
  SPDX-License-Identifier: MIT
-->

# Changelog

## 2.3.4 (2026-12-19)

- Stop checking for duplicate field values
- Optimize string splitting in a few cases

## 2.3.3 (2026-12-13)

- Mark Python 3.15 as supported
- ID3: Read ID3v2.3 extended header sizes correctly
- ID3: Optimize parsing of synchronized lyrics

## 2.3.2 (2026-09-07)

- ID3: Optimize parsing of UTF-16 strings
- MP4: Only parse decoder specific info if it exists
- ASF: Decode strings as UTF-16LE instead of system byte order

## 2.3.1 (2026-08-30)

- Don't open unrecognized files when disabling magic byte detection
- MPEG: Fix parsing of some files with incorrect headers
- OGG/WAV: Read sizes as little endian instead of native byte order

## 2.3.0 (2026-07-31)

- Add 'mime_type' attribute for audio MIME type/codec
- Add 'is_lossless' attribute to indicate lossless audio
- Add 'size' attribute to images for size in bytes
- Add option to disable magic byte detection
- Make XMP metadata available under 'other.xmp' field
- Make bit depth available for lossy files providing it
- Add .asf, .ogv and .wmv to list of supported file extensions
- Mark deprecated 'extra' dictionary as obsolete
- Fix incorrect key when adding common images to 'other' dictionary
- Fix disc/track numbers not being returned as lists in 'as_dict()'
- Only set audio properties with a positive value
- Always read tags and audio properties in a single pass
- ID3: Parse multi-value text frames correctly
- ID3: Parse COMM and USLT frames correctly
- ID3: Fix some errors in parsed size calculations
- ID3: Exclude a few frames with custom structures
- MPEG: Read VBRI and Xing Info headers for duration/bitrate
- MPEG: Fix parsing of layer I and MPEG-2 layer III audio properties
- MPEG: Fix slightly incorrect duration estimation
- MPEG/MP4: Raise ParseError if header is invalid
- MP4: Add 'image/bmp' and 'image/gif' MIME types
- MP4: Fix infinite loop if size of certain sub-atoms is zero
- MP4: Fix incorrect parsing of descriptor size
- MP4: Don't read image data when image reading is disabled
- OGG: Parse multi-stream files correctly
- Speex: Don't read vendor string as comment
- FLAC: Provide actual audio bitrate instead of overall bitrate
- FLAC: Parse VORBIS_COMMENT and PICTURE blocks with invalid size
- FLAC: Ignore subsequent STREAMINFO blocks
- WAV: Include unknown fields in 'other' dictionary
- WAV: Calculate bitrate/duration correctly
- AIFF/WAV: Read whole ID3 chunk before parsing
- ASF: Support parsing additional metadata objects
- ASF: Stop parsing if object size is smaller than header
- ASF: Make magic header detection more strict
- Various performance improvements
- Various code refactors

## 2.2.1 (2026-03-15)

- ID3: Prevent infinite loop due to malformed SYLT strings

## 2.2.0 (2025-12-15)

- Add support for movement, work and grouping fields
- ID3: Make synced lyrics available in 'other.lyrics' (LRC format)
- ID3: Continue reading after encountering empty frame
- ID3: Fix frame reading when image parsing is disabled
- ID3: Exclude more frames containing binary data
- ID3: Avoid unnecessary string decoding
- M4A: Support extended atom sizes
- M4A: Ensure all field names are lowercase
- OGG: Stop reading after reaching EOS page
- Vorbis: Map UNSYNCEDLYRICS field to other.lyrics

## 2.1.2 (2025-08-14)

- M4A: Add a few missing additional metadata fields
- M4A: Support '©com' composer atom
- M4A: Fix reading of multi-value custom fields
- M4A: Use correct encoding when reading data names
- ID3: Don't read entire file to determine duration
- ID3: Skip stray null byte before image data
- Add missing `__version__` attribute
- Avoid some unnecessary work in hot code paths
- Improve a few incomplete type hints

## 2.1.1 (2025-04-23)

- ID3: Stop removing 'b' character from strings
- Port unit tests from pytest to built-in unittest module

## 2.1.0 (2025-02-23)

- Opus: Calculate audio bitrate
- Opus: Take pre-skip into account when calculating the duration

## 2.0.0 (2024-11-03)

- **BREAKING:** Store 'disc', 'disc_total', 'track' and 'track_total' values as int instead of str
- **BREAKING:** 'as_dict()' method (previously undocumented) returns tag field values in list form
- **BREAKING:** TinyTagException no longer inherits LookupError
- **BREAKING:** TinyTag subclasses are now private
- **BREAKING:** Remove function to use custom audio file samples in tests
- **BREAKING:** Remove support for Python 2
- **DEPRECATION:** Mark 'ignore_errors' parameter for TinyTag.get() as obsolete
- **DEPRECATION:** Mark 'audio_offset' attribute as obsolete
- **DEPRECATION:** Deprecate 'extra' dict in favor of 'other' dict with values in list form
- **DEPRECATION:** Deprecate 'get_image()' method in favor of 'images.any' property
- Add type hints to codebase
- Provide access to custom metadata fields through the 'other' dict
- Provide access to all available images
- Add more standard 'other' fields
- Use Flit as Python build backend instead of Setuptools
- ID3: Fix invalid sample rate/duration in some cases
- ID3: Fix reading of UTF-16 strings without BOM
- FLAC: Apply ID3 tags after Vorbis
- OGG/WMA: Set missing 'channels' field
- WMA: Set missing 'other.copyright' field
- WMA: Raise exception if file is invalid
- Various optimizations

## 1.10.1 (2023-10-26)

- Update 'extra' fields with data from other tags #188
- ID3: Add missing 'extra.copyright' field

## 1.10.0 (2023-10-18)

- Add support for OGG FLAC format #182
- Add support for OGG Speex format #181
- Wave: support image loading
- Add support for file-like objects (BytesIO) #178
- Add list of supported file extensions #177
- Fix deprecations related to setuptools #176
- Fix pathlib support in TinyTag.is_supported()
- Only remove zero bytes at the end of strings
- Stricter conditions in while loops
- OGG: Add stricter magic byte matching for OGG files
- Compatibility with Python 3.4 and 3.5 is no longer tested

## 1.9.0 (2023-04-23)

- Add bitdepth attribute for lossless audio #157
- Add recognition of Audible formats #163 (thanks to snowskeleton)
- Add .m4v to list of supported file extensions #142
- Aiff: Implement replacement for Python's aifc module #164
- ID3: Only check for language in COMM and USLT frames #147
- ID3: Read the correct number of bytes from Xing header #154
- ID3: Add support for ID3v2.4 TDRC frame #156 (thanks to Uninen)
- M4A: Add description fields #168 (thanks to snowskeleton)
- RIFF: Handle tags containing extra zero-byte #141
- Vorbis: Parse OGG cover art #144 (thanks to Pseurae)
- Vorbis: Support standard disctotal/tracktotal comments #171
- Wave: Add proper support for padded IFF chunks

## 1.8.1 (2022-03-12) [still mathiascode-edition]

- MP3 ID3: Set correct file position if tag reading is disabled #119 (thanks to mathiascode)
- MP3: Fix incorrect calculation of duration for VBR encoded MP3s #128 (thanks to mathiascode)

## 1.8.0 (2022-03-05) [mathiascode-edition]

- Add support for ALAC audio files #130 (thanks to mathiascode)
- AIFF: Fixed bitrate calculation for certain files #129 (thanks to mathiascode)
- MP3: Do not round MP3 bitrates #131 (thanks to mathiascode)
- MP3 ID3: Support any language in COMM and USLT frames #135 (thanks to mathiascode)
- Performance: Don't use regex when parsing genre #136 (thanks to mathiascode)
- Disable tag parsing for all formats when requested #137 (thanks to mathiascode)
- M4A: Fix invalid bitrates in certain files #132 (thanks to mathiascode)
- WAV: Fix metadata parsing for certain files #133 (thanks to mathiascode)

## 1.7.0 (2021-12-14)

- fixed rare occasion of ID3v2 tags missing their first character, #106
- allow overriding the default encoding of ID3 tags (e.g. `TinyTag.get(..., encoding='gbk'))`)
- fixed calculation of bitrate for very short mp3 files, #99
- utf-8 support for AIFF files, #123
- fixed image parsing for id3v2 with images containing utf-16LE descriptions, #117
- fixed ID3v1 tags overwriting ID3v2 tags, #121
- Set correct file position if tag reading is disabled for ID3 (thanks to mathiascode)

## 1.6.0 (2021-08-28) [aw-edition]

- fixed handling of non-latin encoding types for images (thanks to aw-was-here)
- added support for ISRC data, available in `extra['isrc']` field (thanks to aw-was-here)
- added support for AIFF/AIFF-C (thanks to aw-was-here)
- fixed import deprecation warnings (thanks to idotobi)
- fixed exception for TinyTag misuse being different in different python versions (thanks to idotobi)
- added support for ID3 initial key tonality hint, available in `extra['initial_key']`
- added support for ID3 unsynchronized lyrics, available in `extra['lyrics']`
- added `extra` field, which may contain additional metadata not available in all file formats

## 1.5.0 (2020-11-05)

- fixed data type to always return str for disc, disc_total, track, track_total #97 (thanks to kostalski)
- fixed package install being reported as UNKNOWN for some python/pip variations #90 (thanks to russpoutine)
- Added automatic detection for certain MP4 file headers

## 1.4.0 (2020-04-23)

- detecting file types based on their magic header bytes, #85
- fixed opus duration being wrong for files with lower sample rate #81
- implemented support for binary paths #72
- always cast mp3 bitrates to int, so that CBR and VBR output behaves the sam
- made __str__ deterministic and use json as output format

## 1.3.0 (2020-03-09)

- added option to ignore encoding errors `ignore_errors` #73
- Improved text decoding for many malformed files

## 1.2.2 (2019-04-13)

- Improved stability when reading corrupted mp3 files

## 1.2.1 (2019-04-13)

- fixed wav files not correctly reporting the number of channels #61

## 1.2.0 (2019-04-13)

- using setup.cfg instead of setup.py (thanks to scivision)
- added support for calling TinyTag.get with pathlib.Path (thanks to scivision)
- added appveyor windows test CI (thanks to scivision)
- using pytest instead of nosetest (thanks to scivision)

## 1.1.0 (2019-04-13)

- added new field "composer" (Thanks to Phil Borman)

## 1.0.1 (2019-04-13)

- fixed ID3 loading for files with corrupt header (thanks to Ian Homer)
- fixed parsing of duration in wav file (thanks to Ian Homer)

## 1.0.0 (2018-12-12)

- added comment field
- added wav-riff format support
- use MP4 parser for m4b files
- added simple cli tool
- fix parsing of FLAC files with ID3 header (thanks to minus7)
- added method `TinyTag.is_supported(filename)`

## 0.19.0 (2018-02-11)

- fixed corrupted images for some mp3s (#45)

## 0.18.0 (2017-04-29)

- fixed wrong bitrate and crash when parsing xing header

## 0.17.0 (2016-10-02)

- supporting ID3v2.2 images

## 0.16.0 (2016-08-06)

- MP4 cover image support

## 0.15.2 (2016-08-06)

- fixed crash for malformed MP4 files (#34)

## 0.15.0 (2016-08-06)

- fixed decoding of UTF-16LE ID3v2 Tags, improved overall stability

## 0.14.0 (2016-06-05)

- MP4/M4A and Opus support
