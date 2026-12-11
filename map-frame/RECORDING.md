# Mexico Sold a Gold Mine: voiceover and recording guide

Files in this folder:

| File | What it is |
|---|---|
| `story.html` | The full story page: paper layer, voice timing, paper sounds, Record mode, wide and phone layouts |
| `mexico-gold-mine-wide-1920x1080.mp4` | Finished wide video, rendered frame by frame, with narration and paper sounds |
| `mexico-gold-mine-phone-1080x1920.mp4` | Finished phone video (Shorts, Reels, TikTok), with narration and paper sounds |
| `voiceover.mp3` | Custom narration (Gemini TTS, voice "Charon"), cleaned and leveled to about -16 LUFS. `story.html` plays it automatically (`?voice=0` turns it off) |
| `animated.html`, `index.html` | Earlier versions (animation only, still frame) |

## Voiceover (152 words, 24 sentences)

Read it as written. The **bold** sentences start a new beat.

1. **Mexico sold California for fifteen million dollars.** *(hook, done by about 3 s)*
2. **The treaty was signed on February second, 1848.**
3. It ended a war.
4. **Mexico gave up about five hundred twenty-five thousand square miles.**
5. **Today that's California, Nevada and Utah, plus parts of four more states.**
6. **Do the math.**
7. That's under five cents an acre.
8. **But rewind nine days, to a river in California.**
9. **January twenty-fourth, 1848.**
10. A carpenter named James Marshall spots something shiny in the water at a sawmill.
11. It's gold.
12. **Nobody at the treaty table knew.**
13. Not Mexico.
14. Not Washington.
15. **In December, President Polk confirmed it to Congress.**
16. Then the world rushed in.
17. **By 1852, California mined about eighty-one million dollars of gold in one year.**
18. **One year of gold.**
19. More than five times what America paid for all of it.
20. **Mexico sold a gold mine.**
21. And the man who owned that sawmill? *(twist)*
22. John Sutter.
23. Gold hunters overran his land.
24. He died in debt.

## Beats (timed to `voiceover.mp3`)

Each start time was measured from the narration's pauses and checked by transcribing every sentence clip.

| Beat | Starts on sentence | Start | Caption |
|---|---|---|---|
| 1 | 1 | 0.00 s | Mexico sold California for $15M |
| 2 | 2 | 4.29 s | Signed: February 2, 1848 |
| 3 | 4 | 9.27 s | 525,000 square miles changed hands |
| 4 | 5 | 12.97 s | Seven future US states |
| 5 | 6 | 17.90 s | Under 5 cents an acre |
| 6 | 8 | 21.72 s | But rewind nine days |
| 7 | 9 | 25.62 s | Jan 24: gold at Sutter's Mill |
| 8 | 12 | 34.99 s | Neither government knew yet |
| 9 | 15 | 38.95 s | Washington confirmed it December 1848 |
| 10 | 17 | 43.78 s | 1852 alone: $81 million mined |
| 11 | 18 | 49.81 s | One year, five times the price |
| 12 | 20 | 54.57 s | Mexico sold a gold mine |

Voice ends at 63.67 s; the last frame holds to **65.5 s**. The finished MP4s already have the voice in,
so Steps 1 and 3 below are only needed if you record a different voice yourself.

## Step 1: get the sentence start times

1. Make the voice in your voice tool and download it as MP3 or WAV. Don't trim the silence at the start.
2. Get the start time of each of the 24 sentences. Any one of these works:
   - Many voice tools can export subtitles (SRT) or timestamps. Each subtitle line's start time is a sentence start.
   - **Audacity** (free, Mac and Windows): open the file, click where each sentence starts, and read
     the time in the "Selection" box at the bottom.
   - **CapCut** desktop (free): import the voice, run *Auto captions*, and read each caption's start time.
3. Open `story.html` in Chrome. In the panel under **Voice**, put your times in the box, one per line, and
   add a last line `END 63.4` with the time the voice ends. You can keep the sentence text after each time.
   Click **Apply times**. The beat table shows the new starts. Then click **Play**.
4. To check the sync, choose your voice file under *Preview with your voice file* and press Play.
   The voice plays with the animation.

Or paste the 24 times into the chat, and I'll re-render both MP4s to them exactly. That's the safest route.

## Step 2: record the video

**Safest route: skip screen recording.** The two MP4s in this folder are rendered frame by frame at 30 fps,
so no frames get dropped. Re-render them after you send your times, then go to Step 3.

To record it yourself, set it up first:

- Use **Chrome**. Wait about 5 seconds after opening the page so the map and fonts load.
- Pick **Wide** or **Phone** in the panel. Tick or untick **Paper sounds** and **Progress bar**.
- Screen recorders usually don't capture the page's sound. Click **Download paper sounds (.wav)**
  and add that file in the editor instead.
- Close other apps and tabs so the animation plays smoothly.

### On a Mac

1. Open `story.html` in Chrome and set up the options above.
2. Press **Shift + Command + 5**. Choose **Record Entire Screen**. Under *Options*, set Microphone to **None**.
3. Click **Record** in the bar, then click the yellow **● Record** button on the page.
   The page goes full screen, hides every button and the cursor, waits 3 seconds, plays once, and stops on the last frame.
4. Wait for the last frame. Click the **Stop** button in the menu bar (or press **Control + Command + Esc**).
5. The recording is saved to your Desktop as a `.mov`.
6. Most Macs have a 16:10 screen, so the 16:9 video has thin bars above and below. Crop them off in the editor.
   For the **Phone** layout, choose *Record Selected Portion* in step 2 and draw the box tightly around
   the tall page. Or use the rendered phone MP4.

### On Windows

1. Open `story.html` in Chrome and set up the options above.
2. Click the yellow **● Record** button on the page. It goes full screen and waits 3 seconds.
3. During those 3 seconds, press **Windows + Alt + R** to start the Xbox Game Bar recording of the Chrome window.
   On Windows 11 you can also use the **Snipping Tool**: Windows + Shift + S, switch to video, then select the screen.
4. When the last frame shows, press **Windows + Alt + R** again to stop.
5. The video is saved in *Videos → Captures*.
6. Press **Esc** to leave full screen. The panel comes back.

## Step 3: add the voice in a free editor

**CapCut desktop** is free on Mac and Windows and handles both 16:9 and 9:16, so it's the easiest choice.
**Clipchamp** comes with Windows 11, **iMovie** comes with Macs (16:9 only), and **DaVinci Resolve** is free on both.

In CapCut:

1. **New project.** Import the video (the MP4 from this folder or your recording) and your voice file.
   If you recorded the screen, also import `paper-sounds-….wav`.
2. Set the canvas ratio to **16:9** for the wide video or **9:16** for the phone video.
3. Drag the video onto the timeline so it starts at **0:00**.
4. Drag the voice onto the audio track below it, also at **0:00**. The beat times were measured from the
   start of the voice file, so it must start at exactly 0:00.
5. If you added the paper sounds WAV, put it at 0:00 on another audio track.
6. **Screen recording only:** trim the 3-second wait at the start. Then move the video, voice and sounds
   together, so the first frame of the map lines up with the start of the voice.
7. Set the voice volume to 0 dB. Leave the paper sounds where they are: they're mixed quiet on purpose, peaking at −13.5 dB.
8. Export at **1080p, 30 fps**. For the phone video, export 1080 × 1920.

In iMovie (wide only): *Create New → Movie*. Import the video and voice and drag both to the timeline at the start.
The voice goes under the clip. Then *File → Share → File* at 1080p.

## Keys in `story.html`

Space plays or pauses. R restarts. H hides the panel. Esc leaves full screen.
Address extras: `?layout=phone`, `?sound=0`, `?progress=0`, `?t=12.5` (one frame).
