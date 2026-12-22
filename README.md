Christmas Star ⭐

A little Christmas world you can open in your browser.

It starts with a star. It gets drawn as a wobbly cartoon outline, pops into colour, spins into real gold and drops onto the top of a Christmas tree. Then the camera pulls back and you're standing in a quiet, snowy clearing with a cabin glowing in the distance.

I wanted it to feel less like a website and more like a card you can walk around in.

See it live: add your Vercel link here

Things to try
Say hi to the snowman. He watches your cursor wherever it goes. Click him and see what he does with his hat.
Knock on the cabin door. It opens. There's a fire going, a cat asleep on the rug, and a clock on the wall that shows your actual time.
Click the tree. The lights run all the way down it.
Poke the fire. You'll see.
Put some music on. There are five soft tunes, or you can add your own songs. Yours stay in your browser and aren't uploaded anywhere.
Send a gift. Write a short letter, seal it, and watch it turn into a star and fly up the tree. (It's just for the magic. Nothing is actually emailed or saved.)

Drag to look around, and scroll or pinch to zoom. It works on phones too, but it's at its best on a bigger screen with the sound on.

How it's made

It's plain HTML, CSS and JavaScript, with Three.js for the 3D. There's no framework and nothing to build.

There are also no 3D model files, image files or audio files in here. The trees, the cabin, the snow and the wood grain are all made in code. The carols are old public-domain tunes, played live by your browser.

File	What's inside
index.html	The page, the styling and the gift letter
scene.js	Everything outdoors: the star, tree, snow, snowman and camera
room.js	The inside of the cabin
ui.js	Buttons, the letter animation and adding your own music
music.js	The carols and the sound of the fire
Run it yourself

Opening index.html with a double-click won't work, because browsers block JavaScript modules on local files. Start a tiny server in this folder instead:

bash
python3 -m http.server 8000

Then go to http://localhost:8000. You'll need to be online, since Three.js and the fonts load from the web.

If it feels slow, close a few tabs. The page also lowers its own resolution when your computer is struggling.

Merry Christmas, and thanks for stopping by.

With love, by Nikunj
