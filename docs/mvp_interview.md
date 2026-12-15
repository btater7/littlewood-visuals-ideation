# MVP interview

Questions to settle before writing the spec for the green-screen post-processor MVP.
Where a question has a **Default**, answering "default" accepts it.
Write answers on the `**A:**` lines.

Context: the MVP reproduces a video similar to
`Pirate Radio - Kiss The Prog Vol III (Progressive House w Live Guitars)_480p.mp4`
from three raw camera files plus the DAW session, with BPM-based modulation of the
background visuals.

**User note**: I would like to tack on a few requirements here as well, up front:
- I would like the tool that we eventually produce as a product of this work to be config-file driven. It should be possible to specify exactly what time periods camera `$i$` is on for `$i \in {1, 2, 3}$` (it should also be possible to specify a default rotation). It should be possible to specify when a given filter is on (so, black silhouettes from 05:25 to 05:50), again, with an optional default rotation. Later, when we add more features, it should be possible to specify whether the note counter overlay is on (for any given time period) as well as its coordinates/width/height. Similarly it should be possible to specify the position/size of the logo overlay (over time). Writing it this way, I think the tool (which we should have a working name for soon) should have a concept of "layers" like e.g., GNU GIMP. So the background visuals would be layer `0`, then layer `$i+1$` is in front of layer `$i$`. The syntax of the config file is not important to me so long as it doesn't constrain our implementation language. Something like JSON or JSONL is fine with me. If you can make an argument for another format (for example, a terse format that is light when loaded into context), that works too if there is tooling to allow non-agents (that is, humans) to read and write it.
- It should be possible to save the result of expensive computations; for example, if we use something other than plain color filter (green screen) to isolate silhouettes or other parts of the image, it should be possible to save the cutouts (as a bit mask) per frame. Generally, if we think of the processing done as a pipeline, pipeline stages that take considerable CPU/GPU/other resources should be cacheable. This is so that if we review the output video and mostly like it but want to change a few things (by updating the config file I mentioned in the previous point), doing so shouldn't require an entire hours-long re-run.

## A. Capture

### 1. Recording path
Do the three cameras record in-camera to their own cards, or all into one machine through
capture cards? This decides whether the three files drift apart over an hour, which needs
stretch correction and not only an offset.

**A:** The three cameras are webcams connected to a computer via USB cable. All three are identical: the Insta360 Link 2C camera, and each is in 16:9 (landscape) orientation. The idea would be to record direct to hard drive for all cameras.

I'm glad you mentioned drift, this reminds me of issues I have had recording multiple audio sources on separate devices. Over the time periods our typical videos will be (an hour or so), clock drift is certain to occur if more than one device is used for recording. It will therefore be a hard requirement that all recording, video and audio, takes place on a single machine. If that means we need to downscale or reduce the number of distinct camera angles, or use a different computer, we will have to do so. Which brings me to:

### 1a. Recording computer.
We'll be using either my laptop or my friend's to record video and audio.
- my laptop: HP Touchscreen Business Intel Core Ultra 7 255U (Beat i9-12900H) Intel AI Boost Intel Graphic 64GB DDR5 RAM 2TB SSD WiFi 5 Bluetooth 3 Webcam Windows 11 Pro Silver
- my friend's laptop: see spec screen shot at `/mnt/d/Pirate Radio/Karan computer.jpeg`.

### 2. Camera files
What resolution, frame rate and codec? Does each camera produce one continuous file per
set, or does it split files or stop at a time limit?

**A:** Ideally we'd use 4K resolution for capture, though that will produce enormous files (and would be downsampled heavily for streaming anyway, I assume). I think we should make this configurable in the config. To start, see what resolutions, frame rates, and codecs the cameras support, and those will be the initial options. I will let you decide what the initial defaults for each option will be.

### 3. Crude audio
Is it each camera's own microphone hearing the room, or a line feed of the mix? Room mics
work for alignment but are less precise.

**A:** Each webcam has a microphone although it might be wasteful of compute resources to record audio on each that will then immediately be discarded. Since all video streams will be recorded on a single device, as well as the audio, surely there is a more intelligent way to ensure they are synced by design. For example, REAPER and the cameras might all be initialized by a single driver program (which we would need to build), and that program would be responsible for making sure all are in sync. Previously my friend and I just synced video and audio manually, which is tedious and error prone. So there has to be a better way to deterministically align the two, and figuring that out is part of this project.

### 4. Test material
Is there a real three-camera recording plus its DAW session on `prbox` now? If not, when
will there be one? Until then I'd fake one from the August test clips.

**A:** To clarify, `prbox` is the name of a laptop configured so that I and my friend can `ssh`/`sftp` into it to share files. No real computation will be done there; rather, when my friend and I are done recording a set, we will upload the video files and Reaper set to `prbox` (or the aforementioned orchestrator program from answer 3 will) to a certain directory. On my home computer - the one that Claude CLI is running on right now - there will be a separate process that just polls the given location on `prbox` every so often. When it notices new files, it automatically processes them, then uploads the outputs (combined and processed video and audio, processed audio, and clips) to `prbox`. It will upload the processed audio to our SoundCloud as well.

But to answer your question, for right now, there is no real three-camera recording plus its DAW session yet. We need to record one, and beforehand, we need to finalize whose laptop we're using (mine if it can handle the load, otherwise his) and which DAW (I guess REAPER).

Another point: we need to produce a template project for the DAW as part of this project. We have such a template for Ableton Live, so part of the MVP would be adapting it for REAPER.

## B. Audio and DAW

### 5. How much DAW integration do you want?
Reaper is much easier to drive: its project file is plain text and it can render from the
command line. Ableton has neither.

Let's start with Reaper and pivot if we hit a wall for some reason.

**A:**

### 6. Tracks
What is recorded separately: DJ mix, clean guitar signal, processed guitar, anything else?

**A:** Just those three, exactly: output of the DJ mixer, dry guitar signal, and wet guitar signal. The channel with the dry signal will be off in the mix; it's there just for analysis (conversion to MIDI -> note counter, or if I need to re-amp/re-record a small part to cover up a mistake). The wet guitar signal and the output of the DJ mixer will be combined and run through a light mastering chain to be combined into a single, processed audio output. If it's necessary to conserve CPU, combining the two audio tracks through a mastering chain (so, mixing and mastering them) can be done in a separate stage after recording.

### 7. Loudness
Is the bounced master final, so the program passes it through untouched?

**A:** See previous answer

## C. Where it runs

The actual post-processing that requires heavy compute will run on my home desktop. It's the machine Claude CLI is running on right now. You can capture whatever specs you need. The real time recording will be done on one of the above two laptops (mine or my friend's).

### 8. `prbox`
What OS and GPU does it have? Does processing run there, or does this workstation pull the
files over and render on the 4090? Roughly how big are the files and how fast is the link?

N/A (see above)

### 9. Turnaround
What is acceptable for a one-hour set: overnight, or a couple of hours?

**A:** Overnight would be acceptable.

## D. MVP look

### 10. Keying
The reference used plain colour keying.

**Default:** colour keying with green-tint removal on the edges in the MVP, and AI cutouts
as a later feature. Or do you want the better separation in the MVP?

**A:** I would like to build in the option to do GPU-based separation in the MVP and make it configurable (we can choose whether to use green screen or GPU).

### 11. Looks
Which of black silhouette, white silhouette, black and white, and unprocessed are in the
MVP, and in roughly what proportions? The reference is mostly black silhouette.

**A:** All of the above plus:
- {black,white} silhouette with an {orange,black} border (this is something we can't do using OBS filters) - make colors of each (silhouette, border) config-driven. make border width a configurable number of pixels with a sensible default
- the border itself should be able to pulse in an audio-responsive manner
- [stretch goal, need not be in the MVP if too difficult] border may be not just a line of a given width, but a waveform (resembling an audio waveform, or maybe representing an actual audio waveform) that changes over time

### 12. Camera switching
**Default:** hard cuts on musical phrase boundaries (every 8 or 16 bars), random camera
with no immediate repeat, and look changes on the same boundaries.

Any rules to add, such as minimum or maximum shot length, or how often the centre camera
appears?

**A:** I like the idea of cutting on musical phrase boundaries, but specifying a set length works ok too and is easier to specify in a config file. For the MVP let's just do time-based lengths to start, e.g.
- 0:00-0:10 camera 1
- 0:10-0:20 camera 2
- 0:20-0:40 camera 3

(the above is just an example, you can specify it in the config as you think best)

### 13. Background source
`lounge_v2_blend.mp4` is 44 minutes and the reference set is 61. Should the program loop
one file, chain several, or switch visuals on phrase boundaries? Is the Littlewood
renderer in the MVP or a later feature?

Littlewood renderer is a later feature. (We should keep a running list of these somewhere.)

**A:** `lounge_v2_blend.mp4` is created with `sd-morph` which makes loopable video. For background (layer 0) visuals, it should be possible to specify a list (which would then be played in order, circling around) or a single item (looping being the default if the background video completes before the input video is finished).

It should be possible to set the orchestrator program to close and save the Reaper set and close the video streams, all simultaneously, after N seconds of silence.

### 14. BPM modulation
On pre-made video, what should the beat drive? Options: a brightness or zoom pulse on each
beat, playback speed following the tempo, or cuts between visuals on phrase boundaries.

**A:** a subtle zoom and brightness pulse on beats, stronger on downbeats. I would like to also include "rare" effects, like applying a photonegative effect for a split second on a downbeat. These parameters should all be configurable as well.

### 15. Logo
Static bottom-left in the MVP, as in the reference?

**A:** yes; morphing later. The logo would be its own layer (assigned in the config file, where its size and location would also be specified, with sensible defaults. Bottom-left to start is fine.)

### 16. Output format
1080p60 H.264? Any target bitrate or size?

**A:** This should all be configurable, but those are sensible defaults for the horizontal video output. We're aiming to produce at least clips with vertical 9:16 output as well, as part of the MVP.

## E. Control and acceptance

### 17. How you steer it
**Default:** one command produces a timeline file (cameras, looks, visuals per section,
reproducible from a seed), which you can edit by hand before the final render. A fast
low-resolution draft render lets you check before committing hours. Is that right?

**A:** A timeline file is actually a good name for the config that I've been mentioning in nearly every answer. How you orchestrate the configuration - whether there's a separate timeline file and another file full of fixed parameters, or all in the same file, I leave up to you.

### 18. "Similar to the reference"
What would make you call the MVP done? Proposed criteria:

- Audio and video stay within one frame of each other for the whole set.
- No visible green fringe at normal viewing size.
- Cuts land on phrase boundaries.
- The run finishes unattended.

**A:** 
- Since all audio and video are recorded on one device, with one system clock, they should stay sync'd automatically (of course this will be something we have to check when examining outputs)
- Sure
- Depends on how they are configured, but cuts should be as configured, yes. Every aspect of the video and audio should appear as configured.

Honestly we could potentially do this with more formal requirements and acceptance criteria. I'm starting to lean in that direction (partly habit, partly that I do think shifting effort left makes sense, so I'm not necessarily in a rush to get to a prototype just now). I am open to pushback on it, though.

### 19. Language
You earlier preferred close-to-the-metal.

**Default:** Python for the planning and analysis, with the per-frame work on the GPU, and
C++/CUDA only where it is needed (the Littlewood renderer). Or do you want the renderer in
C++ from the start?

**A:** Close-to-the-metal wherever possible. If you want to do prototyping in a given interpreted language that's fine, though. We might consider a plugin architecture to help modularize prototyping/extension. It need not be part of the MVP if we do one, though.

## F. Scope

### 20. Order after the MVP
You listed guitar MIDI, note counter, sheet music overlay, fretboard overlay, 9:16 output
and highlight clips. Where do the earlier ideas go: AI cutouts, waveform outlines,
eyes-only, logo morphing? A rough priority order is enough.

**A:** Let's make 9:16 output and highlight clips part of the MVP, as well as logo, as well as anything else I have previously said needs to go into the MVP. Anything that I didn't specify as part of the MVP: make those follow-ups, ordered roughly by how difficult you think they will be (easiest first).

There are many, many potential directions we can take this post-MVP. I want to include optional scene transitions (a la CapCut), temporary effects (a la CapCut, OpenShot - camera shake and the like). We can mine existing programs for inspiration, but I feel certain we'll want an effects architecture.

### 21. 9:16
How do you picture two people in a tall frame: crop to one person at a time from the side
cameras, or stack both? This doesn't block the MVP, but it affects how the timeline is
designed.

**A:** That's a good question. Stacking seems easy. You can also do some GPU-based isolation of where one of us is standing per frame and keep that person centered (CapCut can do this, so I think it should be straightforward if compute-intensive on the GPU). Computational intensity is not a huge concern for the clips since we're aiming to make them 15-60 s long. I think GPU-based isolation should be the default.

As with everything, clip parameters should be config-driven.

### 22. Non-goals
Can I write down that real-time use, an OBS plugin and Mac support are all out?

**A:** Real-time recording will be on a laptop, one of the two described in section 1a. Post-processing will be done on the machine Claude CLI is running on right now, whose specs you are welcome to gather. They won't change as we go to MVP implementation and beyond.

---

Please let me know if you have follow-ups. We'll iterate as many times as needed until you're clear on what you want to build for the MVP. I'm leaning towards going the route of a formal requirements document, but feel free to push back and argue for alternate next steps.
