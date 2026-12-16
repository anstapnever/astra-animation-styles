# 4. Comic Book

Loud colors, great for action.

<img src="../previews/04-comic-book.webp" width="360" alt="Comic Book: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a printed superhero comic page that came to life.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Thick black ink outline around everything: #0b0a14, 7 pixels wide on the hero.
- Shadows are never soft. Fill them with halftone dots: a dot every 6 pixels, dot radius 3.5 pixels, in a regular diagonal grid. The lit side stays flat.
- Hero: #fffaf0 with blue dots #4f7dff in the shadow. Accents: #ff6a2b, #ffb52e, #ffd23f. Planet: #ff3f7f with dark dots #7a1468.
- Background: 40 wide rays from one center point behind the hero, in two close purples #231659 and #2a1c6b.
- The helmet glass has two hard diagonal shines, one blue #57b7ff and one white.

HOW IT MOVES
- Redraw 30 times per second.
- The rays turn in small steps, about 7 times per second, like a hand-made loop.
- White speed lines behind the hero change place 15 times per second.
- When the hero catches something, show a star-shaped burst in 4 layers: black, yellow, orange, cream. It pops out fast and shrinks slowly. No words inside it.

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

[← Neon Lines](03-neon-lines.md) · [All 12 styles](../README.md) · [Woodblock Print →](05-woodblock-print.md)
