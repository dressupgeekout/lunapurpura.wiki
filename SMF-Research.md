Primary issue: https://github.com/dressupgeekout/lunapurpura/issues/2

# Tips and tricks

Force a SMF file to be an audio file. It demonstrates how audio data and non-audio data are interspersed with one another.

```
$ ffmpeg -f s8 -ar 22050 -ac 1 -i d2s1surev.SMF d2s1surev.SMF.wav
```