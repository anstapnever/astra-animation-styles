# 12. ASCII

A whole video made of letters.

<img src="../previews/12-ascii.webp" width="360" alt="ASCII: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a movie made only of colored text symbols on a black screen.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- First draw the scene in bright colors on a hidden canvas. Then cover the frame with cells of 8 x 12 pixels and put one symbol in each cell.
- Choose the symbol by brightness, from dark to bright: space . : - = + * c o a s z X O D # % @
- Color each symbol with the color of the scene under it, and make it a bit brighter than the original.
- Bold monospace font, 13 pixels. Background #040409. Under the symbols, show the hidden picture at 20 percent, so the shapes hold together.
- Scene colors: hero #ffffff with blue shadow #8ea2ff, orange #ff8a3d, gold #ffe04d, pink planet #ff6a9a, purple ground #4a3fb0, almost black sky.
- Keep the sky empty, with only a few stars. The hero must be the brightest thing in the frame.

HOW IT MOVES
- Redraw 30 times per second. The cells never move, only the symbols inside them change.

EXTRA CHECK
- Look at the result at phone size. If the hero is hard to read, use simpler shapes and more contrast, not smaller letters.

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

[← Game Boy](11-game-boy.md) · [All 12 styles](../README.md)
