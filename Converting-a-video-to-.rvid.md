### Preparation

1. Download Vid2RVID [here](https://github.com/RocketRobz/Vid2RVID/releases).
2. Download an old build of [VirtualDub2](https://sourceforge.net/projects/vdfiltermod/files/VirtualDub%20pack/version%2020/VirtualDub2_42671.zip/download).
3. Download and install [Audacity](https://www.audacityteam.org/download/).
4. **PC:** Create a folder called `rvidFrames` in the same directory as `Vid2RVID.exe`.    
   **DS/DSi:** Create a folder called `rvidFrames` on the SD root.

### Converting the sound (If your video has audio)

1. Open Audacity.
2. Click `File->Open...`
3. Search for the video file, and open it.
4. Click `Tracks->Stereo Track to Mono`
5. Set Project Rate to 8000hz, 11025hz, or 16000hz.
6. Click `File->Export Audio...`
7. Go to the `rvidFrames` folder.
8. Set filename to `sound.raw.pcm`.
9. Set `Save as type` to `Other uncompressed files`.
10. Under `Format Options`, set header to `RAW (header-less)`, and encoding to `Signed 16-bit PCM`.
11. Click `OK` on the remaining windows. If there is metadata visible, click `Clear`.
12. Since Audacity has added `.aiff` or whatever the extension is, to the end of `sound.raw.pcm`, you'll need to remove that.    
    If you only see `sound.raw.pcm`, make sure that file extensions are set to be shown.

### Extracting the video frames

1. Open VirtualDub2.
2. Click `File->Open video file...`
3. Search for the video file, and open it.
4. Click `Video->Filters...`
5. Click `Add...`
6. Search for `resize`, and click on it.
7. Click `OK`.
8. Under `New size`, change the top-left number to `256`.
9. Under `Codec-friendly sizing`, click `Multiples of 2`.
10. (Optional) If you still notice any blockiness after resizing, then download and use a de-blocking filter.
11. If you want interlaced video (a way of increasing the frame rate), add the `interlaced` filter, and set it to "Even fields first".
12. Click `Video->Frame Rate...`
13. If the frame rate is shown as `current: 23.????`, then under `Frame rate conversion`, click `Convert to fps`, and type in `24`.    
    If the frame rate is above `24.????`, or if the resulting .rvid lags, then under `Frame rate conversion`, click `Convert to fps`, and type in `24`, `15`, or `10`.
14. Click `File->Export->Image sequence...`
15. Set the exact following in this screenshot: ![VirtualDub settings](https://github.com/RocketRobz/Vid2RVID/blob/master/vDub%20export%20settings.png?raw=true)    
    and click `...` to find the `rvidFrames` folder.
16. Click `OK` to export the frames.

### Making the .rvid file

1. Open a text editor.
2. Type in [RVID], then press Enter.
3. Type in the following:   
    > FRAMES = (Number shown on .png of last frame)    
    FPS = (The frame rate number you're using)    
    V_RES = (The vertical resolution of the .png)    
    HAS_SOUND = (Video has sound)    
    AUDIO_HZ = (hz of the audio/sound)    
    COMPRESSED = (Video will be compressed via LZ77)    

    Example result:    
    > FRAMES = 1000    
    FPS = 24    
    V_RES = 144    
    HAS_SOUND = 1    
    AUDIO_HZ = 16000    
    COMPRESSED = 1    
4. Save as `info.ini` in the `rvidFrames` folder.
5. Open `Vid2RVID.exe`, or if on the DS console, `Vid2RVID.nds`.
6. Press `A` to start the conversion.
7. If `sound.raw.pcm` is found in `rvidFrames`, you'll be asked what sample rate the sound is.    
    Go for the project rate you used in Audacity.    
8. You're done! Rename `new.rvid` to a new filename with `.rvid` at the end, then copy it to your SD card to play in the Rocket Video Player!
