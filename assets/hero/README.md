# Hero training footage

These eighteen clips come from the training indexes used by `job-lynovg3em3g1`.
The job's existing local audit identifies the exact EgoDex, EgoStandard,
EgoVerseSlices, AgiBotWorld-Beta, SCJD AgileX, and SCJD TienKung indexes.
`sources.json` records each selected episode, original video, index line,
time range, and output checksum.

Each clip is six seconds of source footage at its original playback speed,
center-cropped to 640 × 360 and encoded as silent H.264, 24 fps, CRF 27,
with `yuv420p` pixels and MP4 fast start. The matching JPEG is a frame one
second into the clip and serves as the static fallback.

The hero shows three horizontal filmstrips, with four video frames fitting
across each row. Each row cycles through six different scenes; the middle row
travels in the opposite direction. Identical groups make the scrolling loop
seamless, and a shared playback clock keeps repeated clips in phase.

Only frames inside the visible strips load and play. Both the strips and
videos pause outside the hero, when the tab is hidden, or when the visitor
uses the pause button. With reduced motion enabled, the strips stay still
and show posters without downloading video until the visitor chooses to play.
