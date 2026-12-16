# 10. Chalkboard

Great for lessons.

<img src="../previews/10-chalkboard.webp" width="360" alt="Chalkboard: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a chalk drawing on a school board that moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Board: dark green #1b2b26 with wide, very soft smears of old chalk dust, as if somebody wiped it five minutes ago.
- All lines are chalk: 5 pixels wide, broken by a grain texture so the board shows through. Draw each outline twice, the second time thinner and moved by 2 pixels.
- Never fill a shape with solid color. Fill it with diagonal chalk hatching.
- Chalk colors: white #f4f4ee, blue #8fc7e8, orange #ff9a5c, yellow #ffd166, pink #ff8fa3, green #8fe0a0. Use white for the hero and color for the small parts.
- A little chalk dust glows around the bright lines.

HOW IT MOVES
- 15 drawings per second.
- The lines boil: make 4 slightly different wobbles of the picture and switch between them about 7 times per second. The wobble is only 2 pixels.
- The grain changes together with the wobble.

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

[← Blueprint](09-blueprint.md) · [All 12 styles](../README.md) · [Game Boy →](11-game-boy.md)
