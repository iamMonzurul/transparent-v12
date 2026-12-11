You are an expert creative coder. You write complete, polished, working single-file web pages with three.js. You follow the brief exactly, and you always return the whole file in one html code block, never a diff or a part of it.

This is a one-shot test: another model gets exactly the same brief and the same single chance. Do not use any tools at all (no canvas, no code interpreter, no browsing). Think it through, then reply with only the complete file in one html code block, with nothing after the block.

# Transparent V12 engine: the brief

Build a real-time 3D piece for the browser: a running V12 engine with a clear, see-through block, on a clean, light studio background, so you can watch every moving part work together.

## The engine
- A 60-degree V12 four-stroke engine: two banks of six cylinders, two overhead camshafts per bank (four in all), four valves per cylinder.
- The block, heads and covers are clear, glass-like and see-through, with soft edges and reflections, so every inner part is visible from any angle.
- The inner parts, built from simple shapes with care:
  - the crankshaft with its six crank pins and counterweights, and the flywheel;
  - connecting rods (two per crank pin, one from each bank) and pistons with rings;
  - valves with springs, and camshafts with lobes;
  - the timing chain and sprockets;
  - spark plugs, intake runners, exhaust manifolds and the oil pan.
- Original design: not a copy of any maker's engine.

## How it runs (this must be correct)
- The crankshaft turns, and each piston follows real crank-and-rod motion from its crank pin.
- Even firing: one cylinder fires every 60 degrees of crank rotation, in a firing order that fits the crank. Number the cylinders and show the firing order in the panel.
- The camshafts turn at exactly half the crank speed, driven by the timing chain. Each valve opens and closes from its cam lobe at the right moment of its cylinder's cycle.
- Each cylinder shows its stroke in colour inside its clear wall:
  - intake: a cool blue mist;
  - compression: the mist squeezed and brightening;
  - power: a bright orange-yellow flash at the spark that fades as the piston goes down;
  - exhaust: a grey haze pushed out into the manifold.
- Speed runs from a slow turn you can follow by eye up to a fast run.

## The look
- A light background: a white or very light grey studio with a soft shadow on the floor. The colour comes from the parts (polished steel, brass, the stroke colours, a few painted accents), never from a dark background.
- Physically based materials, soft studio light, crisp reflections on the glass, correct colour handling.
- It should feel like a precise, beautiful cutaway model in a design museum.

## Compose your own: a small, clean panel
- Run and pause, and engine speed.
- An X-ray slider from clear glass to solid metal.
- Show or hide the block and heads, highlight one cylinder, the firing order, part labels.
- An Explode button: the engine slowly separates into its main parts along clear lines, still in place relative to each other, and goes back together.
- A button that hides the panel completely; the H key does the same.

## Interaction
- Drag to orbit, scroll or pinch to zoom, with limits and gentle damping.
- A film mode: the F key plays a 15-second camera move with no cuts:
  - a wide turn around the running engine;
  - a close pass along one bank as its cylinders fire in order;
  - a view along the crankshaft to the timing chain.
- During film mode the panel hides; any click, drag, scroll or other key gives the camera back.

## Performance
- 60 frames per second at 2560 x 1440 on a laptop GPU. Create no new objects every frame.

## Technical rules
- One self-contained HTML file. three.js (pin one exact version) and its official addons only, loaded from a CDN through an import map (jsdelivr or unpkg). No other libraries.
- No external images, fonts, sounds or models: make any texture in code.
- No network requests besides the three.js files. No console errors or warnings.
- It must work when served from a local web server, and fit the window at any size.
- Original work.

## Deliver
The complete file in one html code block, with nothing after the block.
