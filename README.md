# clip-web

The browser page of clip. It makes a music video that can carry an encrypted file in its pictures, and recovers the
file from the video with the password. Open it at https://douglaz.github.io/clip-web/.

## Quick start

To create a clip, choose a song and, optionally, a data file. To protect the file with a password, enter it in both
password fields. Select **Check capacity**, then **Render MP4** when the file fits. The page downloads `clip.mp4`.
Without a data file, the clip holds random data.

To recover a file, choose **Read a clip**, select the video, enter the same password (or leave it blank if you used a
blank password) and select **Recover file**. The download is named `recovered.bin`.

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
