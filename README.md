# Hoffman Packing Puzzle Viewer

Explore how 27 identical rectangular bricks fit inside a cube. The viewer includes 21 three-dimensional packings. Rotate a packing, change the brick dimensions, or hide the bricks to see the shapes of the gaps between them.

## Explore a packing

Choose a **Solution** in the sidebar. Drag the cube to rotate it, or drag near its edge to roll it. **Reset view** restores the starting camera angle.

- **Bricks**, **Voids**, **Outline**, and **Seams** toggle layers. Use **Select** and click a brick to inspect its dimensions and contacts.
- **Pinwheels** highlights groups of three neighboring bricks. Choose **One at a time** to inspect a single group or **All together** to see where groups share bricks.
- **Completion** walks through how a packing can be built from a starting set of bricks. Use **Next** and **Back** to move through the steps.

In Pinwheels or Completion, the button you clicked becomes **← Packing**. Click it again to return to the standard controls with your solution and camera angle preserved.

## Other views

**1-Factorization** lets you explore the combinatorial structure of 3D, 4D, and 5D examples. Choose a pair of colors to see the alternating cycles they form and try switching the colors on one cycle.

**Carrier Proof** walks through a proof branch with diagrams. Its other two lessons show a relay example and compare the argument with patterns in the solution data.

## Run locally

Download the repository and open `index.html` in a browser. The page contains the viewer code and puzzle data. It runs client-side and loads React, ReactDOM, and Babel from a CDN, so you need an internet connection when opening it for the first time.
