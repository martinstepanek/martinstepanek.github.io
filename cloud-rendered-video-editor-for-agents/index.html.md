# How we built the best cloud-rendered video editor for agents

By Martin Štěpánek (https://martinstepanek.github.io/), published 30 December 2026. Web version: https://martinstepanek.github.io/cloud-rendered-video-editor-for-agents/

In November we launched Timeline at Maxfusion AI. Our goal was to build the best video editor for agents. Agents build and change the video. A person directs them, edits by hand and leaves comments.

![The Timeline editor: the agent's chat on the left, the preview in the middle, and the tracks with video, images, shapes and sound below](https://martinstepanek.github.io/images/cloud-rendered-video-editor-for-agents/editor-1360.webp)

We built it in the cloud so that autonomous agents running in the cloud can use it. An agent like that has no browser. It can't drag a clip, watch the preview or listen to the sound. So everything a video editor normally does in the browser has to work in the cloud too: the edits, the rendering, and looking at the result. And the person in the browser has to see exactly the same video as the agent.

## Give the agent the same operations as a person

An agent works with a timeline through six operations: create, find, read, change, see and export. The agent in our app, Claude or ChatGPT connected over MCP, and the public API all call the same six. They share one core, so it behaves the same everywhere.

The editor uses the same path too. Every edit is a batch of operations, whether a person or an agent makes it. The server validates the batch and applies all of it or nothing. So there is no second, smaller API for agents. Whatever a person can do to the video, an agent can do too.

The agent also gets an editing guide as a skill, and it loads it only when it needs it. It explains how a timeline works, good practice like cutting on beats and keeping captions short, and the loop to follow: read, change, see.

## Describe the video in words

An agent can't watch the footage before it cuts it. So when it reads a timeline, every media file comes with what we found in it, in words: "silences at 0.0–1.2 s, 8.4–9.1 s", "beats every 0.48 s from 0.12 s", "scene cuts at 3.2 s, 7.9 s", "speech from 1.2 s to 8.4 s". The agent can cut on a beat or remove a silence without another call.

A timeline can be big, so the agent reads only what it needs: one part of it, a few elements, or everything on screen in a given time range.

## Make every refusal fixable

When a change can't be applied, the server refuses it in plain words and names the element and the field. For example: "Ice can is 1.62 s long: a clip from it can't be 2.00 s". And when the agent calls an operation that doesn't exist, it gets: "There is no timeline operation 'add_caption'. Did you mean 'add_captions'?"

The answer lists every error at once, each with the values that are allowed. So the agent fixes all of them in one more call, without guessing. It can also check a change first: the server runs it in a transaction, rolls it back, and returns what it would do.

## Let a person and an agent edit at the same time

A person and an agent can work on the same timeline at the same time, and the person never waits for the agent. A few rules make this work:

- **A person always wins.** An agent's change is refused when someone changed the same thing after the agent read the timeline. Then the agent has to read it again.
- **One agent at a time.** A second agent waits up to a minute, and then gets: "Another agent is changing this timeline; try again in a moment."
- **One turn is one version.** Whatever an agent did in one turn can be reverted with one click.

## Let the agent see its work

After a change, the agent asks for frames of the video and gets them as images: single frames at the times it asks for, or contact sheets with up to 100 frames to look at the whole video at once. So the agent checks its own work before it says it is done.

![Six frames of a video as an agent gets them: one frame every two seconds, from 1:04 to 1:14](https://martinstepanek.github.io/images/cloud-rendered-video-editor-for-agents/agent-frames-1360.webp)

## Render the same pixels in the browser and in the cloud

The frames an agent looks at are drawn on a server. The person looks at a browser. The export is rendered on AWS Lambda. All three have to show the same picture. Otherwise the agent checks one video and the user gets another.

Our older video editor had two renderers. The browser drew the preview, and a server made the final video with FFmpeg filters. Two renderers never agree completely.

So Timeline has only one. The renderer is a TypeScript package built on CanvasKit, which is Skia, the graphics engine of Chrome, compiled to WebAssembly. The same package runs in the browser, in the service that draws frames for agents, and in the export. And because it is WebAssembly, it is the same binary everywhere.

![Diagram: one renderer package runs in the browser, in the render service that draws frames for agents, and on AWS Lambda for the export, and all three draw the same frame](https://martinstepanek.github.io/images/cloud-rendered-video-editor-for-agents/one-renderer-1360.webp)

The same code is not enough. It also has to get the same input and do the same math on every machine, so the renderer follows a few strict rules:

- **Time is a whole number.** The document counts frames, and the renderer counts ticks of 1/600 of a second. 600 divides by 24, 25, 30 and 60, so a frame of every export rate starts on a whole tick.
- **Our own math for easings and colour.** The easing curves are not the browser's. They are our own, calculated in whole numbers. The colour conversion of a video frame is one integer formula.
- **No clock and no randomness.** A lint rule bans Date, Math.random, setTimeout and similar functions from the package. The shake effect uses a random generator seeded by the element and the frame, so the same frame always shakes the same way.
- **No system fonts.** Every font is in our own bundle, and every file is named by the hash of its content.
- **One video format.** Every uploaded file is converted once into H.264 with a constant frame rate and a keyframe at least every 30 frames. The renderer never reads the original.

Then we check it. The editor can download the raw bytes of a paused frame, and the server can write the same frame to a file. We compare the two files byte by byte. When a change alters a single pixel, the renderer's version number has to go up.

## Draw the exact frame only when the video stops

There is a price for this. To be the same everywhere, the exact frame is drawn on the CPU, because every GPU draws a bit differently. At the beginning, one full HD frame took about 400 ms on one core. Playback needs a new frame every 33 ms.

So the editor has two paths. While the video plays, the browser decodes it with WebCodecs and draws it on the GPU, from a smaller copy of each file with a low bitrate. This picture is not exact, and it doesn't have to be. A playing frame is gone in 33 ms.

When the user pauses or stops scrubbing, a Web Worker draws the exact frame on the CPU, with the same renderer the export uses, and the editor swaps it in. So every frame a person can stop on is the frame an agent sees and the export will contain.

## Never make the editor wait for the server

Every edit is applied to the local document first and sent to the server after. The server confirms it or refuses it, and when it refuses, only that one edit is rolled back.

We set the budgets before we started. An edit has to show on the next frame, so within 16 ms, and the editor has to open within one second. We measure them on a test timeline with 500 elements and 3,000 edits in its history. These are the things that helped the most:

- **Keep the playhead out of React state.** Only the components that draw something for the current frame listen to it. And the tracks render only the clips that are visible.
- **Download only the bytes you need.** The player never downloads a whole file. It asks for the bytes of the few frames it needs with a range request.
- **Let the first frame download alone.** Everything else waits until the first frame is drawn: the next clips, the audio, the prefetch. On our test timeline that took the first frame from almost 4 seconds to less than a second and a half.
- **Draw the exact frame off the main thread.** With the Web Worker, an edit made while the exact frame was being drawn went from 320 ms to 13 ms.
- **Draw nothing when nothing changed.** A drag that is held by a snap point, or an edit of a clip that is not under the playhead, paints nothing.
- **Compress the WebAssembly.** CanvasKit is a 7 MB file. Compressed, the browser downloads about 3 MB.

Some problems show up only in a real browser. A hardware video decoder hands out only about 16 frames at a time, and it silently stops when the page keeps holding them. And Chrome kept GPU memory for every video frame we uploaded as a texture, so playback ran out of it after a few minutes. Now we copy every decoded frame out of the decoder right away, and convert it to RGB in our own shader.

New features land in the editor all the time. So every night CI compares tonight's build with the last good one, and tells us which PR made the editor slower.

## Split the export between 200 Lambdas

At the end of October, before the launch, a 20-second video with captions took more than 6 minutes to export. Four days later it took 30 seconds. A 3-minute video went from 5 minutes to 35 seconds.

A video is cut into segments, each half a second to two seconds long. Every segment is rendered by its own AWS Lambda invocation, up to 200 at the same time. One more invocation mixes the audio while the segments render, and the last one joins everything. Every segment starts with a keyframe and uses the same encoder settings, so the join only copies the encoded video. Nothing is encoded twice.

![Animation: a video is cut into 40 segments, every segment is rendered by its own Lambda at the same time, and the join puts them into one file](https://martinstepanek.github.io/images/cloud-rendered-video-editor-for-agents/export-lambdas-1200.webp)

The join downloads the segments in parallel, 32 at a time, and puts them into one file. It also makes the video's thumbnail, so the finished file is never downloaded again. A cold export takes about as long as its slowest segment plus the join.

The Lambda function runs the same Docker image as our render service, so there is still only one renderer. This is what made it fast:

- **More and smaller pieces.** The first segments were 10 seconds long, and each Lambda had one worker drawing frames. Now the segments are short, on the biggest Lambda there is, with five workers drawing frames in parallel.
- **The bigger Lambda is the cheaper one.** Lambda bills memory multiplied by time, so the bigger function costs 2.5 times more per second. But the smaller one had a single worker drawing frames, ran for minutes, and left part of the CPU we paid for idle. The bigger one keeps all its cores busy and finishes much sooner. Together with the other changes here, an export came out at about half the cost, by our estimate. So we got the faster option and the cheaper option at once.
- **Read only what is needed.** A segment doesn't download its source videos. FFmpeg reads only the bytes of the frames it needs, straight from S3.
- **Less work around the drawing.** We profiled one frame and removed what it didn't need: a new copy of every video frame, layers blended over parts of the picture they don't touch, a slower way of sampling images. That took a frame from 578 ms to 207 ms without changing a single pixel.
- **Draw a repeated frame once.** When nothing moves between two frames, the second one is not drawn. The encoder gets the first one again.

One more came in December. Decoded video frames were marked as possibly transparent, so Skia did extra math on every pixel of every frame. But video has no transparency. Marking the frames as opaque took the drawing of one full HD video frame from 110 ms to a tenth of a millisecond. It also changed some pixels by 1 or 2 out of 255, so the renderer's version number went up.

## Don't render the same thing twice

Every segment has a key: a hash of everything that decides its pixels. That means the renderer's code, the fonts, the encoder settings, the source files and a description of every frame in the segment. Before a Lambda renders a segment, it checks whether a file with that key already exists. If it does, the file is only copied.

So after one edit, the export renders only the segments that changed. And we don't wait for the Export button. After every change an agent makes, we start rendering the segments in the background right away. For a person, we start when they stop editing for 5 seconds. When the agent or the person asks for the export, most of the work is already done.

In production, about 4 of 10 exports of videos up to a minute have every segment already rendered. Then there is nothing left to render, only the join, and the export is almost immediate: about 4 seconds for a short video.

## What we did not build

We considered writing our own rendering engine in Rust to replace CanvasKit. The estimate was 10 to 20 ms per frame. But the export would get only about 2x faster, because 200 Lambdas already hide the cost of one frame. What is left is cold starts, encoding and the join. And we would have to maintain our own graphics engine forever.

We also thought a faster renderer would let agents look at their work more often. That was overstated. By our estimate, rendering is about 10 to 15% of one look. The rest is the model: uploading the image and thinking about it.

So we optimized everything around the renderer first, and the engine is still only a page of notes.

## Build tools for agents

Most of this is not about video. We believe more and more work will be done by autonomous agents. And most of the tools we have today were built for a person with a screen and a mouse. Agents need tools built for them: the same operations people have, answers they can act on, and a way to see the result.

The future belongs to agents, and we have to build tools for them. Our video editor is only one of many.

Do you also adapt your tools for agents?

---

Discuss: X https://x.com/st3pan3k/status/2139297872298340737 · LinkedIn https://www.linkedin.com/pulse/how-we-built-best-cloud-rendered-video-editor-agents-martin-%C5%A1t%C4%9Bp%C3%A1nek-fsrgf · Medium https://levelup.gitconnected.com/how-we-built-the-best-cloud-rendered-video-editor-for-agents-c814b5110526
Follow Martin Štěpánek: X https://x.com/st3pan3k · LinkedIn https://www.linkedin.com/in/martin-st3pan3k
