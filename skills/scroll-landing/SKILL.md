---
name: scroll-landing
description: Build an Apple-style scroll landing page from a short video clip. The person or product is cut out of every frame with LTX Alpha Gen, and scrolling plays the clip frame by frame inside a sticky stage, with type and graphics layered around it. Use when someone wants a scroll-driven hero, a product reveal, an athlete or brand page, or "a page that plays as you scroll" from a video they have or will generate.
---

# Scroll landing page from a video clip

The page holds a tall scroll track. Inside it a stage sticks to the screen, and the scroll position picks the frame of
the clip. The subject is cut out of the clip, so it moves over your own design (paper, type, gradients) instead of
sitting in a video rectangle. Reference build: `site/` in this repo (LOMAX, live at https://lomax-amirmushich.vercel.app).

## 1. The clip

- 4 to 8 seconds, locked-off camera, the whole subject in frame the whole time. Camera moves fight the scroll.
- Plain or empty background makes the cut-out cleaner. 24 fps is enough.
- Shoot it, or generate it with any video model. Ask the user which; never invent footage of a real person.

## 2. The cut-out: LTX Alpha Gen

- Run the clip through **LTX Alpha Gen** (LTX Playground at console.ltx.io, Alpha Gen; or the LTX API if the user has
  access). It returns the subject with an alpha matte for every frame. No green screen, no frame-by-frame masking.
- Check the matte on the hard frames: fast limbs, hair, the ball, contact with the floor.
- Two ways to bring it to the web:
  - **Bake it onto the page background** (what LOMAX does): composite the subject over the exact page colour or
    texture offline, then export plain H.264. Smallest files, works in every browser.
  - **Keep the alpha**: WebM VP9 with alpha for Chrome and Firefox, plus HEVC with alpha (.mov) for Safari. Bigger
    and fussier; use it only when the background behind the subject changes.

## 3. Encode for scrubbing

Seeking is the bottleneck. Encode so every seek is cheap:

```
ffmpeg -i subject.mov -vf "scale=1440:-2,format=yuv420p" -c:v libx264 -crf 22 -g 4 -bf 0 -movflags +faststart -an run.mp4
```

`-g 4` puts a keyframe every 4 frames. `-an` drops audio. Aim for 1 to 3 MB for the clip.
For very short clips an image sequence (WebP frames drawn to a canvas) is smoother still, at the cost of more requests.

## 4. The page

```html
<section class="track" id="track">            <!-- height: 100vh + the scroll length you want -->
  <div class="stage">                         <!-- position: sticky; top: 0; height: 100vh -->
    <video src="run.mp4" muted playsinline preload="auto"></video>
    <!-- type, graphics, other layers -->
  </div>
</section>
```

```js
const FPS = 24, LAST = 120;                    // frames in the clip - 1
const track = document.getElementById('track'), video = track.querySelector('video');
let queued = false;
addEventListener('scroll', () => {
  if (queued) return; queued = true;
  requestAnimationFrame(() => {
    queued = false;
    const run = track.offsetHeight - innerHeight;
    const p = Math.min(1, Math.max(0, (scrollY - track.offsetTop) / run));
    const f = Math.round(p * LAST);
    if (video.readyState >= 1) video.currentTime = f / FPS + 0.001;
    // drive the other layers from f: type that appears, a counter, a second colour landing
  });
}, { passive: true });
```

- Tie every other change to the frame number `f`, not to time, so it stays in sync both ways when people scroll back.
- Scroll length: about 30vh per 12 frames feels natural. Much longer and the motion reads as slow motion.
- Preload the clip and the first frame's layers before you show the page; show a still poster until then.
- Phone: keep the subject in view (crop or follow it), test with a real thumb scroll.

## 5. Check before you ship

- Scroll fast, slow and backwards: no blank frames, no jumps, layers in sync.
- Throttle the network to Fast 4G: the first screen shows within a couple of seconds.
- Total page weight: LOMAX is under 3 MB with the clip, nine print layers and fonts.
- For a screen recording, scroll at the clip's own speed (frames ÷ fps seconds). Slower than that and the motion steps.
- Title, description, OG image and a plain-text "how it was made" section, so search and AI answers can read the page.
