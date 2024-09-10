**Welcome to the InfiniteGPURivers wiki!**<br>
Here I will provide some basic information on how to play around with the simulation.<br>

### Keybinds
Moving is done with WASD, spacebar and shift, you can look around with the mouse and adjust speed with the mouse wheel.<br>
The simulation can be toggled with T and Vsync with V.<br>
Theres also camera roll with the arrow keys and an old but faster renderer can be toggled with G.<br>
To change the keybinds see the [MovementController](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/MovementController.java).

# Tinkering
The most important files are [the Main file](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/Main.java), [compute shaders](https://github.com/Chrissblock99/InfiniteGPURivers/tree/master/src/main/java/me/chriss99/shader/compute) and the [height based gradient](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/shader/gradient.frag).

### Height map size and simulation steps per frame
In [the Main file](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/Main.java) the xSize, zSize and simulationStepsPerFrame variables can be found at line 23. They are used to adjust the size of the height map and simulation steps per frame.<br>
These are to be approached carefully as setting them too large will decrease simulation speed or even crash your PC at extremes.
A 1k\*1k area consumes more than 3.8MB of VRAM.<br>
On my Radeon RX6800 5 simulation steps per frame is the max to have a 1k\*1k map be iterated at 60FPS.
Turning this number too high crashed my PC. <details>I calculated that running 1k steps on a 10k\*10k map should take about 5 minutes, but after like 20 minutes of waiting (during which my PC locks up cause the GPU is very occupied) i noticed my fans didnt spin anymore, figured my kernel had paniced and had to forcefully shutdown.</details>

### Simulation parameters
The compute shaders contain parameters at the top which are the same as the one in the research paper I implemented (with some extra).
Note that some parameters are used multiple times in different shaders and will need to be adjusted everywhere for normal results.<br>
A summary of all values and their defaults can be found at the top of the [GPUTerrainEroder](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/GPUTerrainEroder.java)

Theres also [initTextures](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/shader/compute/initTextures.comp), where you can play around with how the initial terrain is generated.

### Height rendering (old render mode)
Line 10 in the [gradient shader](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/java/me/chriss99/shader/gradient.frag)<br>
    float gradient = pos.y/60 + .5;<br>
computes a 0 to 1 gradient for the heightmap, the value 60 should be adjusted to reflect your maximum terrain height.

