# 1. Pixel Art

Looks like a game from your childhood.

<img src="../previews/01-pixel-art.webp" width="360" alt="Pixel Art: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: pixel art, like a 16-bit console game at night.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The whole picture lives on a small grid of 216 x 270 blocks. One block is 5 x 5 real pixels. Scale it up with image smoothing turned off, so every edge is a hard step.
- Use few colors. The background has at most 16 levels per color channel, and a 4 x 4 Bayer dither pattern hides the steps. The dither must be visible in the sky. The hero keeps the exact colors below.
- Sky from top to bottom: #0a0b25, #1a1750, #4a2a7c, #8a3f86. Ground: #5a4fae with a bright top line #8f84e0.
- Hero: #f3f5ff in the light, #aab4e0 in the shadow. Accents: orange #ff8a3d and gold #ffd35c.
- Every shape has only two tones, light and shadow. No smooth gradients on the hero.
- Add a very soft glow over the final picture: blur a copy by 20 pixels and add it at 25 percent.

HOW IT MOVES
- Redraw the art 30 times per second, not 60. That small step is part of the style.
- Moving things snap to the 5 pixel grid. Nothing may sit between two blocks.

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

[All 12 styles](../README.md) · [Paper Cut →](02-paper-cut.md)
