Welcome to the InfiniteGPURivers wiki!<br>
Here I will provide some basic information on how to play around with the simulation.<br>
The simulation can be toggled with T and Vsync with V.

The most important files are [the Main file](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/Main.java), [compute shaders](https://github.com/Chrissblock99/InfiniteGPURivers/tree/master/src/main/java/me/chriss99/shader/compute) and the [height based gradient](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/shader/gradient.frag).

In the Main file the xSize and zSize variables can be used to adjust the size of the height map. Be careful when going into the thousands with these, as it will consume GBs worth of VRAM. At 10000\*10000 you will also experience lag (and an utter incapability to simulate anything at reasonable speeds). <br>
Additionally line 170 (will probably change and i'll forget to update it) specifies how many simulation steps to do per frame:<br>
    gpuTerrainEroder.erosionSteps(1);<br>
As with the height map size, be very careful with this. On my Radeon RX6800 22 is the max to have a 1000\*1000 map be iterated at 60FPS.
Turning this number too high can actually crash your PC. <details>I calculated that running 1000 steps on a 10000\*10000 map should take about 5 minutes, but after like 20 minutes of waiting (during which my PC locks up cause the GPU is very occupied) i noticed my fans didnt spin anymore and figured my kernel had paniced.</details>

The compute shaders contain parameters at the top which are the same as the one in the research paper I implemented (with some extra).
Note that some parameters are used multiple times in different shaders and will need to be adjusted everywhere for normal results.

Lastly line 10 in the gradient shader<br>
    float gradient = pos.y/250 + .5;<br>
computes a 0 to 1 gradient for the heightmap, the value 250 should be adjusted to reflect your maximum terrain height.

Theres also initTextures, where you can play around with how the initial terrain is generated.

