## Testing

As the project doesn't have too much user input after opening, my testing mostly revolved around trying different rendering inputs and seeing if the program successfully handled them. I compared the success of these outputs to what I initially hoped to accomplish at the beginning of this semester. Below are details regarding the different forms of input I attempted.

### 2D Triangle

This was the first major objective for this project, as it proved the successful implementation of everything I had worked on up to that point. For roughly the first 2/3rds of the project I wasn't able to do much testing other than checking for the lack of segmentation faults, as so much work is required for rendering to be possible.

![](https://i.imgur.com/YbpXG6J.png)

![](https://i.imgur.com/jQT6gqC.png)

The code for the 2D Triangle testing exists in the final code of the project within the vertex and fragment shaders. The information for the triangle and its colors is explicitly stated within the shader files themselves. I was able to render different colors easily, and left the "rainbow" triangle as the final demonstration to show the capability of multi-color rendering.

### 3D Cube

The 3D cube was the next major milestone I hoped to achieve, as the 3D implementation would drastically increase the possible rendering capabilities of this engine. It involved pivoting from explicit information in the shaders to loading game objects into manually maintained memory through game objects and models.

Unfortunately, I wasn't able to complete this objective before Senior Project Day. I've been able to successfully open the window without errors or segmentation faults, but the screen would remain empty without any objects in view.

![](https://i.imgur.com/GlWGzvM.png)

I was convinced that this might've been due to issues with the camera placement, which I had worked on between successful tests of the 2D Triangle and any successful 3D Cube test. However, no amount of tinkering with the camera properties would fix this, and tests with the 2D Triangle still properly loaded it onto the screen. I was then convinced (and still am) that the problem lies somewhere within the artist.cpp (drawing) source file, or transport.cpp (object loading) source file, as I combed through the game object and model files for issues and found none. This will be something I investigate further after graduation.

The code for the 3D Cube also exists within the final code of the project, though unused, within the test-game.cpp source file. Previous versions of the vertex and fragment shaders were required to test it, as these would implicitly pass information regarding what would be later loaded into the command buffer.

### Lighting and Texture Mapping

While I initially hoped to have lighting and texture mapping models at this point in the semester, I was unable to finish these features.

## Evaluation

While I'm disappointed I was unable to get neither 3D rendering nor lighting and texture mapping working, I believe this is more a symptom of me underestimating the amount of work required to get the absolute foundation accomplished with working in Vulkan. I'm proud of what I was able to accomplish, and feel that the amount of consistent work and deep changes in commits shows that. While it is true that I may have not met a good portion of my initial goals, I achieved arguably the hardest one in being able to start rendering _anything_ at all. I'm mostly satisfied with the increased understanding in the rendering process of game engines I learned throughout this project, and am excited to continue work on projects like this into the future. 

As for looking back at what could've been done differently, I believe I may have made more efficient use of my time if I more accurately understood what the overall format of my code would look like at the beginning of my project. While I was still wrapping my head around what would all need to be included in a rendering engine, I wasn't exactly clear on the different classes I would need to fulfill particular aspects of the program. Had I not had to go through 2-3 refactors to prevent segmentation fault problems and to more logically pass information around in my code, I may have been able to properly finish 3D rendering. I also could've spent more time learning how to more accurately use the vertex and fragment shaders to create more elaborate and interesting rendering tests, even in 2D space.