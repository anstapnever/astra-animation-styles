# 7. Anime

The one everybody stops to watch.

<img src="../previews/07-anime.webp" width="360" alt="Anime: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a modern anime film, clean cel drawing in front of a bright painted sky.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- The hero is drawn with thin lines, 2.6 pixels, in dark purple #262052. Never use pure black.
- Cel shading with exactly two tones and a hard edge between them: white #ffffff in the light, blue #9db2f2 in the shadow. Accents: #ff7a3c and #ffb25e.
- Sky from top to bottom: #0c1550, #2b3aa8, #7a56c8, #ff8fb0, #ffd2a0. The horizon is the brightest place.
- Big soft clouds built from circles in three layers: purple shadow #b98fe0, pink middle #ffc2d0, warm white top #fff3e6.
- The helmet glass shows a small sunset and a few stars, plus one curved white shine.
- Over 100 small stars in the dark part of the sky, and a wide soft band of light across it.

LIGHT
- Add bloom: blur a copy of the picture by 16 pixels and add it with screen at about 34 percent.
- A warm glow rises from the horizon on one side.
- The top and the bottom of the frame get a little darker and bluer.

HOW IT MOVES
- Smooth, 60 frames per second. Clouds drift in two layers at different speeds.
- A shooting star crosses the sky for half a second now and then.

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

[← 1930s Cartoon](06-1930s-cartoon.md) · [All 12 styles](../README.md) · [Van Gogh →](08-van-gogh.md)
