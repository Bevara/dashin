# dashin

This filter reads MPEG-DASH manifests (.mpd) and HLS playlists (.m3u8), chooses the quality of each stream from the download rate, and fetches the segments. It understands the spatial relationship description (SRD) of tiled videos, 360-degree ones included. HLS playlists are read when their segments are fragmented MP4, not MPEG-TS.

## Modules to go with it

This module fetches the segments and hands them to `isobmff_1`; the decoders are
those of the streams. It needs `mm_solver_1.0.11`.

| Session | `with` |
|---|---|
| H.264 + AAC | `isobmff_1;dashin_1;openh264_1;libfaad_1` |
| Tiles that are videos of their own (SRD) | `isobmff_1;dashin_1;openh264_1` |
| Tiles of one HEVC picture (`hvc2` and `hvt1` tracks) | `isobmff_1;dashin_1;tileagg_1;libde265_1` |

## Tiled 360-degree video

On a `<canvas>` with the `interactive` attribute, add `#360` to the address of the
manifest: an SRD mosaic does not say by itself that it is spherical. The compositor then places each tile on the
sphere, equirectangular, and tells this filter which ones the viewer sees. The
others are stopped, and fetched again when the view turns. Give the mosaic a small
picture of the whole as well (an adaptation set that covers every column and row):
it is drawn below the tiles, and shows until they are there.

The tiles of one HEVC picture are all fetched: they go through one decoder.

## Sources

`dmx_dash.c`, `dash_client.c`, `mpd.c` and `m3u8.c` are GPAC's. The size of an
SRD mosaic is computed from its number of columns and rows, not from the sum of
the tiles received, which counted the picture of the whole as well. In a browser,
the manifest is waited for: a server that sends it in pieces, without a
`Content-Length`, made the session fail.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute dashin_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
