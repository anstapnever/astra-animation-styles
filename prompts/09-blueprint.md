# 9. Blueprint

Shows how things work, great for product videos.

<img src="../previews/09-blueprint.webp" width="360" alt="Blueprint: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: an engineering blueprint where the drawing moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Background: solid blue #0f3f97 with a square grid every 25 pixels. Every fifth line is brighter.
- Everything is thin white line art #f2f8ff, 1.8 to 2.4 pixels. Fill the shapes with half transparent dark blue, so you can see the parts behind.
- One second color only: warm yellow #ffcf7a, for center lines and important parts.
- Show how the object is built: joints as small circles with a cross, dashed center lines, hidden edges as dashes, diagonal hatching on glass and under the ground line.
- Add measurement lines with arrows on both ends: one for the height of the hero, one for the width of another object. The numbers must fit the drawing.
- A white frame around the sheet and a small title block in the bottom right corner with the name of the object, the scale and the sheet number. Use a monospace font.

HOW IT MOVES
- Smooth, 60 frames per second.
- The center lines and the round guide on the head move together with the hero. The measurement line stays on the ground.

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

[← Van Gogh](08-van-gogh.md) · [All 12 styles](../README.md) · [Chalkboard →](10-chalkboard.md)
