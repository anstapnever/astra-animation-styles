# 5. Woodblock Print

Old Japanese art that moves.

<img src="../previews/05-woodblock-print.webp" width="360" alt="Woodblock Print: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: an old Japanese woodblock print (ukiyo-e) that moves.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Flat areas of ink with a thin dark contour #161a2b, about 3.5 pixels wide.
- Only a few old pigments: deep blue #17335a, sea blue #2d5f88, cream #efe3c4, brick red #c9402c, ochre #e0a83c, soft green #6f9d74.
- The sky uses one slow hand-wiped gradient: #0d1a38, #17335a, #3d6a86, and warm #b98f62 at the horizon.
- Far away stands one mountain with a snow cap. In front of it roll big curling waves with claw-shaped foam made of small cream circles.
- The ground is the classic pattern of overlapping wave circles in cream and blue.
- Long flat clouds with round ends cross the sky.
- Cover everything with a wood grain texture: long wavy lines that bend around one knot, blended with overlay at about 55 percent.
- Put one small red seal in the top left corner with a simple star sign. Do not write fake Japanese letters.

HOW IT MOVES
- Redraw 15 times per second. Each pose should look like its own print.
- The waves move slower than the ground, the mountain does not move at all.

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

[← Comic Book](04-comic-book.md) · [All 12 styles](../README.md) · [1930s Cartoon →](06-1930s-cartoon.md)
