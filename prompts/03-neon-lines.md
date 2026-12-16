# 3. Neon Lines

Glows in the dark, great for music videos.

<img src="../previews/03-neon-lines.webp" width="360" alt="Neon Lines: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: glowing neon line art, like bent glass tubes on a black wall.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Background is almost black: #05050d at the top, #0a0820 in the middle, #1a0d3c near the ground.
- All shapes are filled with near black #06060f, so parts in front hide parts behind. Only the outlines glow.
- Lines are 4.5 pixels wide with round ends. Each line has a glow of its own color, blurred by 18 pixels.
- Give each part its own color: body #eef2ff, helmet glass #48e0ff, belt and trim #ff8a3d, gloves #ffb13d, shoe soles and planet #ff4fa0, hills and craters #7a6bff, small creatures #4dffa6.
- Below the ground line, add a soft purple glow that fades out in 150 pixels.
- Keep big empty black areas. Neon looks expensive only when there is a lot of dark around it.

HOW IT MOVES
- Smooth, 60 frames per second.
- When the hero catches something, that object flashes brighter for 0.2 seconds and throws short sparks.

BUILD
- One index.html file, Canvas 2D, 1080 x 1350 pixels. No libraries and no image files: draw everything with code.
- Every frame comes from one function draw(t). The same t must always give the same picture, so use a seeded random and never call Math.random inside draw.
- The loop is 6 seconds long. The last frame must flow into the first one with no jump, so everything that moves must repeat a whole number of times in 6 seconds.

THE HERO
- The hero is big: about half of the frame, close to the middle. Leave a lot of empty space only if this style asks for it.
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

[← Paper Cut](02-paper-cut.md) · [All 12 styles](../README.md) · [Comic Book →](04-comic-book.md)
