# Cymatic Swell Visualiser — Prompt History (Redacted)

User prompts from the AI-assisted development of the Cymatic Swell Visualiser. One-liner and administrative messages have been removed. Spelling has been corrected for readability; content and meaning are unchanged. Full development period: October 23 – October 30, 2025.

---

## Message (2025-10-23 07:55:29)

Where did we get up to for this visualisation?

---

## Message (2025-10-23 08:03:38)

v4 looks the best but the HUD elements in 14 are a better design. Can we build on the visualisation in 14 (it seems to do little in terms of visible animation) to make it look more like the line work of 4?

---

## Message (2025-10-23 08:07:25)

What can we do to make the patterns look like they move from the swell more convincingly?

---

## Message (2025-10-23 11:56:52)

Getting there. North and south directional movement is not convincing — any ideas?

---

## Message (2025-10-23 12:23:59)

Looks like this is doing the opposite of what we need — we need perpendicular to what this is doing.

---

## Message (2025-10-24 10:12:31)

The lines just don't look like they are moving in the direction of the arrow and the process seems resource heavy. Is there a way to do this with procedural generation in mind as a method?

---

## Message (2025-10-24 10:17:16)

Ok, two things — make it so the edges of the visualisation are never seen in the viewport, and we need to change the relative intensity of the treatments. For example, at the lowest wave height it looks like it could be more like a 1m swell.

---

## Message (2025-10-24 10:27:25)

We don't want the graphics to wash out as the swell height increases. And let me know what process is visualising the swell period?

---

## Message (2025-10-24 10:29:39)

We need the whole scene to be further from the camera (yet the edge not visible) so that the relative size changes are not enlarged into abstract at large wave values.

---

## Message (2025-10-24 11:09:32)

Can we see what it looks like with the camera more directly above the plane of the visualisation?

---

## Message (2025-10-24 11:11:34)

Swell period needs to be relatively smaller overall — smallest size looks good but it gets too big to look right at higher values.

---

## Message (2025-10-24 11:13:19)

Ok, the waves look like some sort of double-up waves. Is there a way to make them more singular?

---

## Message (2025-10-24 11:15:14)

Still not as good — what about a little angle on the camera now?

---

## Message (2025-10-30 11:00:46)

Is it possible to make the lines more sketch-like — as in hand drawn — perhaps using Three.js textures and/or lighting?

---

## Message (2025-10-30 11:03:54)

Overlay is stationary and looks rubbish. Another idea — what if the lines were lines of particles instead? My worry would be that it's memory heavy.

---

## Message (2025-10-30 11:05:37)

Can hardly see anything — what colour are the particles?

---

## Message (2025-10-30 11:12:33)

Visualisation is not in the middle of the canvas and moving way too fast.

---

## Message (2025-10-30 11:28:27)

Need to ensure we never see the edge of the visualisation.

---

## Message (2025-10-30 11:32:23)

I see one line of particles leave the viewport and then nothing.

---

## Message (2025-10-30 11:37:31)

This is getting nowhere. Let's work on a plan for what I want and decide the best technique to use. Like, we started with a particle system or perhaps shader distortion. I want to visualise live swell data from Minnamurra Point (Mystics Beach), Australia. First we need to get basic wave visualisation down — from a top-down, map-like perspective. Then I want to visualise the refraction and wrapping of waves as they hit the beach/coast. I also want it to look sketch-like and hand rendered to some extent — either via texture or accumulation of lines/lines of particles. What do you think?

---

## Message (2025-10-30 11:42:28)

1 — We want it to be recognisable as the Minnamurra coastline. 2 — Depends on how it functions and looks — full refraction may be too memory heavy. 3 — A mix of both.

---

## Message (2025-10-30 11:47:42)

First let's decide if particle trails is the best approach? Trails could be of value if they add directional effect or even wind direction indication to something like this example, where particles or similar are in a grid (I would want many more than this). Here is a reference: https://threejs.org/examples/?q=wave#webgl_points_waves

---

## Message (2025-10-30 11:51:09)

Let's just try particle size as the height indicator — shaded waves are not convincing, unless there is more happening close to the grid that a top-down angle can not see.

---

## Message (2025-10-30 12:06:41)

Coastline should be on the left — and is it meant to look like the coast of Minnamurra Beach?

---

## Message (2025-10-30 12:13:31)

Ok, we want to zoom in a bit on that — in frame from 2km below Stack Island — so zoom in and make the map fill the canvas, at least vertically for now. And the swell direction arrow is the opposite to the swell direction — check the degrees are not off too.

---

## Message (2025-10-30 12:16:14)

Move the map down a little more so we can see Farm Beach. Can you fill the viewport with the visualisation even if the land is moved further left?

---

## Message (2025-10-30 12:19:28)

Nope, move the map down more — or in other words I want to move up the coast.

---

## Message (2025-10-30 12:21:37)

Yes, like that — but now we have a gap at the top of the viewport?

---

## Message (2025-10-30 12:23:26)

No, we want land at the top — the map can't cut off there.

---

## Message (2025-10-30 12:28:34)

It kind of does, but the orange line does not continue — I fear you are avoiding needing the next tile north?

---

## Message (2025-10-30 12:38:55)

No, not sure what is happening. Firstly let's make the waves relatively smaller — to near scale of the map, without getting silly small. For example, a 2m swell and 10 second period looks like a 500m period — need to rethink relative scale.

---

## Message (2025-10-30 13:12:19)

Let's go with that for now. Noting that the animation was not playing.

---

## Message (2025-10-30 13:16:45)

Refraction is way off — what can we research or find an example of to base this on? One thought is that the fidelity of the refraction along the land needs to be increased.

---
