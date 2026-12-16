# 11. Game Boy

4 shades of green and you are 8 years old again.

<img src="../previews/11-game-boy.webp" width="360" alt="Game Boy: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a game on an old green handheld console from 1989.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The whole picture uses exactly four colors: #0f2a18, #2a5628, #789e24, #c0d640. Not one pixel may have another color before the screen effect.
- The grid is 180 x 225 blocks, one block is 6 x 6 real pixels. Image smoothing is off.
- Draw the scene in gray first. Then turn brightness into the four greens with a 4 x 4 Bayer dither.
- The hero must stand out: use the lightest green on the hero, a thick darkest outline around it, and the two middle greens for the background.
- Details are big and simple. The helmet glass is one dark shape with two light blocks as a shine.

THE SCREEN
- On top, draw a thin dark line between all blocks, like a real LCD.
- Add a very light reflection in the top left corner.

HOW IT MOVES
- 15 frames per second. Everything jumps from block to block.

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

[← Chalkboard](10-chalkboard.md) · [All 12 styles](../README.md) · [ASCII →](12-ascii.md)
