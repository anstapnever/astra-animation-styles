# 6. 1930s Cartoon

Black and white, even the planet has a face.

<img src="../previews/06-1930s-cartoon.webp" width="360" alt="1930s Cartoon: an astronaut runs and catches stars">

Copy the prompt, put your idea in the brackets, send it to GPT-6.3 Astra.

```text
Make a short looping animation in this style: a black and white cartoon from the 1930s, scanned from old film.

MY IDEA
[YOUR IDEA, for example: an astronaut runs across a small planet and catches falling stars]

LOOK
- Only black, white and grays. No other color at all.
- Rubber hose arms and legs: smooth bent tubes with no elbows and no knees. Thick black outline, 6 pixels.
- The hero has a big white face with tall black pie-cut eyes (an oval with a slice missing) and a wide open smile.
- White gloves with three short black lines on the back of the hand. Big dark shoes.
- Give a face to something that should not have one: the planet, a rock, a tree.
- Background: gray watercolor look, light in the middle #5a5a5a and dark at the edges #111111.

OLD FILM
- Film grain over everything, changed on every drawing.
- The whole picture shakes by 1 to 3 pixels, as if the film is loose.
- A few thin white scratches from top to bottom, small black dust spots, a dark vignette that flickers a little.

HOW IT MOVES
- 20 drawings per second.
- Everything bounces to one steady beat, also the things in the background.
- The hero blinks once every 3 seconds.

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

[← Woodblock Print](05-woodblock-print.md) · [All 12 styles](../README.md) · [Anime →](07-anime.md)
