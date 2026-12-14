# 1zblog-assets

Video streams for [1z.md](https://1z.md), served with GitHub Pages at
`https://rbstxt.github.io/1zblog-assets/`.

```
videos/<name>-<hash>/master.m3u8   HLS master playlist, highest rendition first
videos/<name>-<hash>/poster.jpg    image shown before playback
videos/<name>-<hash>/<height>p/    one folder per rendition
    index.m3u8                     media playlist
    init.mp4, seg_000.m4s, ...     fMP4 segments (~4 s)
```

`<hash>` is the start of the source file's SHA-256, so a replaced video always gets
a new URL. Renditions run from 144p up to the source height.

Everything here is generated and pushed by `scripts/host-videos.mjs` in the blog
repository when an article is published.
