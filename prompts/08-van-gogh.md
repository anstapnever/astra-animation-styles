# 8. Van Gogh

A painting that comes alive.

<img src="../previews/08-van-gogh.webp" width="360" alt="Van Gogh: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a thick oil painting in the manner of Van Gogh, with every brush stroke visible.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- First draw the scene with simple flat shapes on a hidden canvas. Then paint it again with brush strokes that take their color from that hidden picture. Show only the strokes.
- Three passes: big strokes 40 x 12 pixels, middle strokes 23 x 7, small strokes 14 x 5. The small ones go only where there are edges and details: the face, the hands, the outline.
- Strokes in the sky follow a flow field: they swirl around the planet and around every star. On the edge of an object, strokes run along the edge.
- Every stroke is different: change its length and width by up to 40 percent, make it a little lighter, darker, warmer or colder than its neighbor, and bend it slightly. Add a thin light line on its upper side and a thin dark line on its lower side, so the paint looks thick.
- Colors of the sky mix into each other through the strokes. There are no clean bands with a hard border.
- Sky: #102a6b, #1f4c9c, #4f8fb8, and #a9c9a6 near the horizon. Stars are big yellow spots #fff3a6 with rings of yellow and blue around them.
- Hero: warm white #f4ecc8 with blue shadows #8fb0cf. Accents: #ee8a24, #f4b73a, #ffe14d.

HOW IT MOVES
- 15 paintings per second.
- Keep every stroke at the same place from frame to frame and change only its color and, slowly, its angle. If the strokes jump around, the picture flickers and the style breaks.

EXTRA CHECK
- The hero must be easy to see. If it melts into the sky, add more small strokes on the hero and more contrast around it.
- If the picture looks like embroidery, the strokes are too small and too equal. Make the big ones bigger.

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

[← Anime](07-anime.md) · [All 12 styles](../README.md) · [Blueprint →](09-blueprint.md)
