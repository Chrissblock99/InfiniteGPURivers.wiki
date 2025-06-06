**Welcome to the InfiniteGPURivers wiki!**<br>
Here I will provide some basic information on how to play around with the simulation.<br>

### Keybinds
Moving is done with WASD, spacebar and shift, you can look around with the mouse and adjust speed with the mouse wheel.<br>
The simulation can be toggled with T, Vsync with V and theres a wireFrame mode on E.<br>
Render distance is adjustable with M and N, you can enable iteration debug info with I and roll the camera with the arrow keys.<br>
Theres also the F key, which saves the currently simulated region as a heightmap to the images folder (crashes with too large terrain heights).<br>
To change the keybinds see the [InputController](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/kotlin/InputController.kt).

# Tinkering
The most important files are [the Main file](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/kotlin/Main.kt) and [compute shaders](https://github.com/Chrissblock99/InfiniteGPURivers/tree/master/src/main/glsl/compute).

### Simulation parameters
The compute shaders contain parameters at the top which are the same as the one in the research paper I implemented (with some extra).
Note that some parameters are used multiple times in different shaders and will need to be adjusted everywhere for normal results.<br>
A summary of all values and their defaults can be found at the top of the [GPUTerrainEroder](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/kotlin/erosion/GPUTerrainEroder.kt)

Theres also [genHeightMap](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/glsl/compute/genHeightMap.comp), where you can play around with how the initial terrain is generated.

### Colors and lighting
Most major visuals can be changed in [the fragment shader](https://github.com/Chrissblock99/InfiniteGPURivers/blob/master/src/main/glsl/tesselation/colors.frag).
It has access to the (untransformed) position, normals, wether it is rendering water or not and the camera position.
Additionally there is "otherHeight" which contains the water height if terrain is being rendered or the terrain height if water is being rendered. This is used to stop rendering water that is covered by terrain or color underwater terrain differently.