# 2. Paper Cut

Soft and handmade, great for kids stories.

<img src="../previews/02-paper-cut.webp" width="360" alt="Paper Cut: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: layered paper cut-out animation, like a handmade pop-up book filmed from above.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Every part is a separate sheet of colored paper: each arm, each leg, the head, each hill, each star. Flat color only, no gradients and no outlines.
- Each sheet casts a real shadow on the sheet below it: color rgba(6,8,28,0.55), moved 4 pixels right and 8 pixels down, blurred by 13 pixels. Big background sheets get a bigger and softer shadow.
- Each sheet has a thin light edge, like the white core of cut paper.
- Background: 4 big wavy rings of dark blue paper stacked around the planet: #111a3f, #17224f, #1d2a5f, #243470.
- Hero: cream #f7efdf and #e3d6bd. Accents: #ef6a3a, #f6a74a, #f7bf45, #58b98a. Ground: #5066ad.
- The planet hangs on a thin thread from the top of the frame.
- Cover the picture with a paper fiber texture: thousands of short curved hairs in light and dark gray, blended with overlay.

HOW IT MOVES
- Stop motion feeling: redraw only 15 times per second.
- Shift the fiber texture a little 5 times per second, as if each photo was taken again.
- Stars swing softly on their own, like paper on a string.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
- If my hero has its own well-known color (a fox is orange), keep that color, take the closest one from the list and use a darker version of it as the shadow.
- My idea comes first. If it names a place (a roof, a road, a kitchen), draw that place in this style and drop the parts of the background that do not fit.
- If my idea is not about space, then the helmet, the planet and the stars in this prompt are only examples. Use the same lines, colors and tricks on the things from my idea and do not add an astronaut.

MOVEMENT
- The hero has weight. It squashes a little when it lands and stretches a little when it jumps. Legs bend at the knee.
- Feet never slide: a foot on the ground moves at exactly the same speed as the ground. A boat or a car must ride on its surface in the same honest way.
- The world reacts to the hero: a splash, dust or sparks when it lands, hits or catches something.
- Things close to the camera move faster than things far away. The camera stays still.
- Put no text in the frame unless my idea or this style asks for it.

CHECK YOUR OWN WORK
- Save the frames at 0, 1.5, 3 and 4.5 seconds as images and look at them.
- Ask yourself: can I read the hero on a phone screen? Is anything cut off? Do the colors match the list above? Does it really look like this style, or like a normal drawing with a filter on top?
- Fix the biggest problem, look again, and repeat until it is clean.
- Then export a 60 fps MP4 with ffmpeg. If this style redraws slower than that, hold each drawing for several frames. If you have no ffmpeg, give me the HTML file.
```

[← Pixel Art](01-pixel-art.md) · [All 12 styles](../README.md) · [Neon Lines →](03-neon-lines.md)
