This article describes how to use the various command line tools which Luna Purpura provides.

### `tools/fakesqs2`

SQS2 compression is unknown to FFmpeg, VLC, vgmstream, and, well, virtually all audio software ever. We'll need to reverse engineer it. However, it turns out that the far more popular, well-understood compression scheme "SDX2" is a fairly close approximation. `fakesqs2` is a Ruby script which "patches" a AIFF-C file with SQS2 compression and writes a new file which pretends to be encoded with SDX2 compression. This allows the most of the audio for most of the _Rockett_ titles to be audible, but note that it's heavily distorted.

```
usage: fakesqs2 [options ...] file
    -i, --in-place                   overwrite input file
    -o, --outfile PATH               path to write new file
```

You can safely use `fakesqs2` on AIFF files, and AIFF-C files which do not use SQS2 compression. A copy of the original file will be generated instead.