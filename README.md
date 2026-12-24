# clip-web

The browser page of clip. Open the file hidden in a clip someone sent you, or make a music video that can carry an
encrypted file in its pictures. Open it at https://douglaz.github.io/clip-web/.

## Quick start

The page opens on **Read a clip**. To recover a file from a clip someone sent you:
1. Save or download the video to your device first — from WhatsApp, Signal or another app, or from YouTube at 480p or
   higher. (The page cannot fetch a video from a link because it blocks network connections while working.)
2. Choose the saved video file, enter the same password (or leave it blank if none was used) and select **Recover file**.
- **Time.** When the read starts, the page estimates how long it will take on this device, and how long it can take
  with a wrong password. It then shows the time left. At first the estimate can be a range, until it picks which format
  to try first.
- **Download button.** After the read, a button with the file's name and size saves the recovered file again.
- **File name.** A recovered file that starts like a JPEG, PNG or GIF downloads as `recovered.jpg`, `recovered.png` or
  `recovered.gif`. Any other file downloads as `recovered.bin`.
- **Exact bytes.** The download holds exactly the bytes the clip carried, including any metadata that went in with
  them.
- **Preview.** The page also shows a preview, without metadata, with the picture's dimensions, format and size, when
  it can decode the picture within the input limits below.

To create a clip, switch to **Create a clip**, choose a song and, optionally, a data file. Then pick a format: each card
says what should fit in your song. To protect the file with a password, enter it in both password fields. Select **Check capacity**, then **Render MP4** when the file fits. Where
the browser supports choosing a destination file, the page saves the MP4 straight to disk as it renders. Otherwise it
uses the browser's private storage when available (or memory for clips up to 10 minutes; renders over 10 minutes are
refused if neither direct saving nor private storage is usable), downloads `clip.mp4`, and shows a button that saves it
again. **Check capacity** shows the capacity and, when the data fits, its size and its share of the capacity. With
**Shrink image to fit** not selected, a file that is too large is refused with both sizes. Without a data file, the clip
holds random data. After **Check capacity** you can still change the title, artist and style or colours. The render uses
them as they are when you select **Render MP4**.

The format sets how the clip looks and how much it holds. **Life** is the default.

| Format | Look | Average KB per minute of song | Range |
|---|---|---:|---:|
| Storm | Bright symbols that fall fast and fade, in five colour themes | 131 | 122 to 143 |
| Rain | The same symbols and themes as Storm, falling slower | 92 | 80 to 99 |
| Shapes | Small shapes around a ring that follows the music, in nine styles | 86 | 74 to 97 |
| Life | Coloured squares that are born and die on a dark grid | 67 | 50 to 97 |
| Life Robust | The same as Life, with fewer colours | 50 | 37 to 72 |
| Shapes Robust | Fewer, larger shapes that change less often, in the same styles | 41 | 38 to 46 |

The numbers come from seven songs at 1080 lines, at each format's default limit. The page has the full table, with what each format
handles. The only real copies of Rain and Storm tested so far are one of each from WhatsApp at standard quality.

Each format has a card with a moving example. Changing the style or the colours changes the example of the selected card. Once you choose
a song, each card also shows about how much room the format has in it. With a data file too, it says **Should fit**, **Might fit** or
**Probably too big**. For a file that is probably too big, it also gives the length of music that the file would need. With **Shrink image
to fit** selected, the cards show only the room. These are estimates. **Check capacity** gives the exact answer. **Pause examples** stops
the moving pictures.

To fit a JPEG, PNG or GIF picture into the clip, select **Shrink image to fit**, then **Check capacity**.
- **Metadata.** The page removes the picture's metadata, such as the camera details and GPS location.
- **No re-encoding when it already fits.** The compressed image data stays as it is when all of these hold:
  - the picture fits once its metadata is gone;
  - its orientation tag calls for no rotation or mirroring;
  - it keeps its format;
  - it is not an animated PNG;
  - it is not a JPEG that needs a colour conversion.
- **Otherwise the page re-encodes the picture.**
  - **First try.** It encodes the picture at its original size with the best setting: JPEG quality 95, full-colour PNG,
    or a 256-colour GIF with every frame. If that fits, the page uses it.
  - **Search.** Otherwise it looks for the largest size that fits with each setting. JPEG goes from quality 95 down to
    35. PNG tries full colour, then palettes of 256 down to 16 colours. GIF tries the same palettes, first with every
    frame and then with fewer frames (see **Animation speed**).
  - **Comparison.** Among the results that fit, it keeps the one with the highest peak signal-to-noise ratio against the
    original. Detail lost by shrinking counts, as well as lost colours and compression artefacts. It compares at the
    original size, or at a smaller common size when that would exceed a fixed pixel budget. For an animation it
    compares up to 12 moments spread over its duration.
  - **Time.** The search has a work budget. Once the budget is spent, the page returns the best result if one fits.
    Otherwise, it tries each remaining setting at the smallest size and stops at the first fit. In desktop Chromium
    tests, the slowest measured decode and fit took about 25 seconds.
- **Animation speed.** An animated GIF kept as a GIF averages at least 8 frames per second over its original playing
  time, keeps at least two frames, and plays as long as the original. An original slower than 8 frames per second
  keeps every frame. The page tries the fewest allowed frames only if it has found no fitting result with more
  frames. If nothing fits within these limits, it refuses the picture.
- **Floor.** The longest side never goes below 96 pixels, or the picture's own size if smaller. A picture that does not
  fit even there is refused, with the smallest size reached and the limit.
- **Input limits.** The page handles pictures up to 64 MiB, 8,192 pixels per side and 24 million pixels. Animations can
  have up to 240 frames and 48 million canvas pixels across all frames. Larger pictures are refused.
- **Result.** After a successful fit, **Check capacity** shows the picture with a line above it. The line gives:
  - the original and fitted dimensions, format and size in KB;
  - the share of the original width that remains, and the share of the capacity the picture uses;
  - the JPEG quality, colours, frames and frame rate, where they apply.

  The picture fills the preview box, enlarged or shrunk, so heavy shrinking is easy to see. **Actual size** shows it
  at its own pixel size, and **Fit to box** goes back.
- **Without the option.** If **Shrink image to fit** is not selected, the file goes into the clip unchanged, metadata
  included. If such a picture is too large, the refusal suggests selecting the option.

**Output image format** keeps the input format or converts the picture to JPEG, PNG or GIF.
- **Transparency.** JPEG puts transparent areas on white, and GIF keeps each pixel either fully transparent or opaque.
- **Animation.** An animated GIF that stays a GIF keeps its animation, at the speed described above. Converting an
  animated GIF to JPEG or PNG, or fitting an animated PNG, keeps only the first frame.

Keep the original file. After sharing a clip, download the shared copy and read it back before you rely on it.

## Browser and limits

- Use a current desktop Chrome or Edge. The automated tests ran in headless Chromium.
- Song formats include MP3, M4A, ADTS AAC (.aac), WAV with supported PCM, A-law or μ-law audio, FLAC, Ogg and
  Matroska audio (.mka). For video, use MP4, MOV, MKV or WebM. AVI is unsupported. Creating a clip requires H.264
  encoding at the chosen size and a decoder for the song's audio. If the audio codec is neither MP3 nor AAC, the
  browser also needs AAC or Opus encoding. Reading requires a decoder for the video's codec.
- Songs and videos can be up to 60 minutes long. Creating clips over 10 minutes requires direct file saving or usable
  browser private storage (reading clips up to 60 minutes works without either). Videos can be up to 4,096 pixels per
  side. A read handles up to 216,000 frames per pass. Its time limit grows with the video: at least 30 minutes, up to 6
  hours for a 1-hour clip.
- On devices with multiple processors and enough memory, the page uses up to four helper worker threads for rendering
  and reading, falling back to one thread when memory or processors are limited.
- In a 10-minute, 1080-line Shapes test, creating the clip took about 4.5 minutes and reading it took about 7 minutes
  with four helper threads (22 and 21 minutes on one thread), producing a 760 MB MP4. On one thread, a 1-hour,
  1080-line Life clip took 49 minutes to create and 17 minutes to read, producing a 4.5 GB MP4 (21 minutes to create
  and 8 minutes to read at 720 lines, 2.8 GB MP4). Peak memory summed across Chromium processes stayed up to 2.3 GB
  during creation and 2.5 GB during reading.
- The page makes and reads one clip at a time, not sets of clips.

## Privacy

The host sees requests for the page and its files. The examples of all formats and styles come in one file, requested when
you first open **Create a clip**. That request can tell the host that you opened it, but not which example you look at. Your song, video, data file and password are processed in the
browser and are not uploaded. The page and its workers block network connections while they work. If the browser cannot
save the MP4 straight to a file you choose and private storage is available, the page keeps a temporary copy there and
tries to delete it when you start another operation, switch between **Read a clip** and **Create a clip**, or reopen
the page after closing it (cleanup is best effort if the browser blocks removal). With a blank password, anyone with a
readable copy of a clip can recover its file.

This is an experiment. Nobody outside the project has reviewed the encryption, or whether a clip can give away that it
carries a file.

## Licence

This repository holds only the built page. The names of its script, styles and examples change with their content. The files of the
last version stay for browsers that still have the old page. The copyright holders distribute the clip application in executable form
under separate terms, and its source code is not public. Third-party components are distributed under their own
licences, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).
