# clip-web

The browser page of clip. It makes a music video that can carry an encrypted file in its pictures, and recovers the
file from the video with the password. Open it at https://douglaz.github.io/clip-web/.

## Quick start

To create a clip, choose a song and, optionally, a data file. To protect the file with a password, enter it in both
password fields. Select **Check capacity**, then **Render MP4** when the file fits. The page downloads `clip.mp4`.
Without a data file, the clip holds random data.

To fit a JPEG, PNG or GIF picture into the clip, select **Shrink image to fit**, then **Check capacity**.
- **Metadata.** The page removes the picture's metadata, such as the camera details and GPS location.
- **No re-encoding when it already fits.** The compressed image data stays as it is when all of these hold:
  - the picture fits once its metadata is gone;
  - its orientation tag calls for no rotation or mirroring;
  - it keeps its format;
  - it is not an animated PNG;
  - it is not a JPEG that needs a colour conversion.
- **Otherwise the page re-encodes the picture.**
  - It starts at the original size and, while the picture does not fit, reduces the longest side step by step.
  - At each size it tries JPEG quality from 35 up to 95. For PNG it tries full colour, then smaller palettes. For GIF
    it tries smaller palettes. The tightest palette allows at most 16 colours.
- **Floor.** The longest side never goes below 96 pixels, or the picture's own size if smaller. A picture that does not
  fit even there is refused, with the smallest size reached and the limit.
- **Input limits.** The page handles pictures up to 64 MiB, 8,192 pixels per side and 24 million pixels. Animations can
  have up to 240 frames and 48 million canvas pixels across all frames. Larger pictures are refused.
- **Preview.** After a successful fit, **Check capacity** shows a preview of the picture the clip will carry.
- **Without the option.** If **Shrink image to fit** is not selected, the file goes into the clip unchanged, metadata
  included.

**Output image format** keeps the input format or converts the picture to JPEG, PNG or GIF.
- **Transparency.** JPEG puts transparent areas on white, and GIF keeps each pixel either fully transparent or opaque.
- **Animation.** An animated GIF that stays a GIF keeps its animation. Only when space is very tight does it lose
  frames, and its total duration stays the same. Converting an animated GIF to JPEG or PNG, or fitting an animated PNG,
  keeps only the first frame.

To recover a file, choose **Read a clip**, select the video, enter the same password (or leave it blank if you used a
blank password) and select **Recover file**.
- **File name.** A recovered file that starts like a JPEG, PNG or GIF downloads as `recovered.jpg`, `recovered.png` or
  `recovered.gif`. Any other file downloads as `recovered.bin`.
- **Exact bytes.** The download holds exactly the bytes the clip carried, including any metadata that went in with
  them.
- **Preview.** The page also shows a preview, without metadata, when it can decode the picture within the input limits
  above.

Keep the original file. After sharing a clip, download the shared copy and read it back before you rely on it.

## Browser and limits

- Use a current desktop Chrome or Edge. The automated tests ran in headless Chromium.
- Song formats include MP3, M4A, ADTS AAC (.aac), WAV with supported PCM, A-law or μ-law audio, FLAC, Ogg and
  Matroska audio (.mka). For video, use MP4, MOV, MKV or WebM. AVI is unsupported. Creating a clip requires H.264
  encoding at the chosen size and a decoder for the song's audio. If the audio codec is neither MP3 nor AAC, the
  browser also needs AAC or Opus encoding. Reading requires a decoder for the video's codec.
- Songs and videos can be up to 10 minutes long. Videos can be up to 4,096 pixels per side. A read handles up to
  36,000 frames per pass and stops after 30 minutes.
- In the 10-minute, 1080-line Life and Shapes tests, creating a clip took 8 to 18 minutes and reading it took 4 to 19
  minutes. Peak memory summed across Chromium processes was about 3 GB during creation and 2 GB during reading. Each
  MP4 was about 1.5 GB.
- The page makes and reads one clip at a time, not sets of clips.

## Privacy

The host sees requests for the page and its files. Your song, video, data file and password are processed in the
browser and are not uploaded. The page and its worker block network connections while they work. With a blank
password, anyone with a readable copy of a clip can recover its file.

This is an experiment. Nobody outside the project has reviewed the encryption, or whether a clip can give away that it
carries a file.

## Licence

This repository holds only the built page. The copyright holders distribute the clip application in executable form
under separate terms, and its source code is not public. Third-party components are distributed under their own
licences, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).
