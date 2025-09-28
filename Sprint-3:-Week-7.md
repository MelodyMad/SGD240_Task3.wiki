**Goal:** Implement basic procedural map generation

<u>What Was Completed: </u>
-	A basic Perlin noise map was created during this week’s class and is under the main branch; however, to build upon the map, a branch was created called Advanced_Perlin_Noise_Generation
-	I created a procedurally generated terrain using Perlin noise with multiple drawing modes, which is good for testing. There are also multiple customisable variables that were added to create a specific world.

<u>Scripts Created:</u>
-	_TextureGenerator:_ is a static class that creates the colours on the map based on the height determined by the Perlin value from PerlinNoise, and the colour is selected by the developer in the Unity editor.
-	_PerlinNoise:_ is a static class that creates a Perlin noise map by calculating a float perlinValue using the Mathf.PerlinNoise which is a built-in Unity function. 
-	_MeshGenerator:_ is a static class that generates a mesh of triangles on the map, and then the Perlin noise value from PerlinNoise is used to calculate the height of the mesh.
-	_MapDisplay:_ is a public class that uses the information formulated in the MapGenerator to visually display the map in Unity. 
-	_MapGenerator:_ is a public class that generates the noise map and coloured map based on the heights and textures.

<u>Objects Created:</u>
-	An empty was created called Map, where an empty Plane and an empty Mesh were added to it. In the Map, the MapGenerator script was added to generate the terrain colour, height and other customisable variables. The MapDisplay script was added as well to create a reference to the Plane and Mesh.

<u>Screenshots:</u>
 
 
<img width="545" height="225" alt="image" src="https://github.com/user-attachments/assets/b45c6408-31f8-4d0d-a11d-48b8e623f8b4" />
<img width="514" height="271" alt="image" src="https://github.com/user-attachments/assets/591c8001-2839-43a3-bcad-f26aa4760e69" />
<br>
<img width="495" height="304" alt="image" src="https://github.com/user-attachments/assets/e432c9da-1cc2-4287-8ab2-c4d171f5c65c" />
(Basic Colour map)
<br>
<img width="488" height="300" alt="image" src="https://github.com/user-attachments/assets/2106453f-df86-49e6-ae72-ade9a3f4ac5c" />
(Implementing Octaves)
 <br>
<img width="484" height="301" alt="image" src="https://github.com/user-attachments/assets/a58a8cbe-abcf-4c31-b585-cbff235974c0" />
(Decreasing Persistence)
 <br>
<img width="473" height="293" alt="image" src="https://github.com/user-attachments/assets/016af030-841e-449f-9601-1d40cd642cd7" />
(Increasing Persistence)
 <br>
<img width="438" height="272" alt="image" src="https://github.com/user-attachments/assets/7c1fea24-6e43-4f8f-b5bf-664bcaed8a70" />
(Low Lacunarity) 
<br>
<img width="494" height="304" alt="image" src="https://github.com/user-attachments/assets/b49df768-7c31-4cea-9504-ea45e2bf94ed" />
(Increased Lacunarity)
<br>
<img width="479" height="296" alt="image" src="https://github.com/user-attachments/assets/7039647f-46da-415e-9d2d-768b4efc73dc" />
(Increase Noise Scale)
<br>
<img width="503" height="311" alt="image" src="https://github.com/user-attachments/assets/512d52cf-20da-4492-bb10-5aed80201a31" />
(Decrease Noise scale)
 <br>
<img width="471" height="290" alt="image" src="https://github.com/user-attachments/assets/954c1543-19e3-4a57-8468-c4fa96a5c24a" />
(Noise Map)
 <br>
<img width="554" height="284" alt="image" src="https://github.com/user-attachments/assets/8bc48081-a8bc-4c11-a1ec-1d34cbca5516" />
(Mesh Map with High Height Multiplier)
 <br>
<img width="510" height="263" alt="image" src="https://github.com/user-attachments/assets/d33c4c64-5445-423a-aba0-2f6245eea805" />
(Decrease Height Multiplier)
 
<br>
<br>

PerlinNoise.cs
```
for (int y = 0; y < mapHeight; y++)
        {
            for (int x = 0; x < mapWidth; x++)
            {
                float amplitude = 1;
                float frequency = 1;
                float noiseHeight = 0;

                for (int i = 0; i < octaves; i++)
                {
                    float xCoord = (x-halfWidth) / scale * frequency + octaveOffsets[i].x;
                    float yCoord = (y-halfHeight) / scale * frequency + octaveOffsets[i].y;

                    float perlinValue = Mathf.PerlinNoise(xCoord, yCoord) * 2 - 1;
                    noiseMap[x, y] = perlinValue;
                    noiseHeight += perlinValue * amplitude;

                    amplitude *= persistance;
                    frequency *= lacunarity;
```
<br>

<u>What I Researched:</u>
-	I researched procedural generation tutorials, like [How I Learned Procedural Generation](https://www.youtube.com/watch?v=XpG3YqUkCTY&t=27s), to get a better understanding of the concepts of what I am implementing and how. 
-	I have been following this YouTube tutorial ([Procedural Landmass Generation (E01: Introduction)](https://www.youtube.com/watch?v=wbpMiKiSKm8)) for creating a procedurally generated world, which has been very helpful. 

<u>What I Learned: </u>

I have learned a lot about lacunarity, persistence, and how multiple noise maps (octaves) can be layered to create more realism in the map. 
 
<u>Decisions Made:</u>
-	I chose Sebastian Lague’s YouTube playlist on procedural generation for consistency and clarity, while covering all the aspects that I require.  
-	I chose to use Perlin noise for its simplicity, and Unity has a built-in feature for it. By implementing octaves, it can turn a simple environment into a more complex and realistic map.

<u>Reflection:</u>
-	A problem that I encountered was trying to find an adequate tutorial to follow and what type of procedural generation I would implement. This was solved by conducting further research on YouTube tutorials available, going through what resources have been provided within the module materials.
-	Another problem was when I imported some materials from the Unity Asset Store, and they were not showing up correctly. I resolved this issue by changing the material type from Standard to Universal Render Pipeline Lit. I then had to reassign the base and metallic maps from the imported textures in the Surface Inputs section in the Unity editor.
-	A concern was from following the YouTube tutorial, within the MapGenerator script on line 49, the use of the function “FindObjectOfType<MapDisplay>();”. In the Unity console, a warning was raised that FindObjectOfType<T>() is obsolete and deprecated, and therefore it was advised to use “FindFirstObjectByType<MapDisplay>();” instead. 

MapGenerator.cs
```
 // Draw the map so that it is visible
        MapDisplay display = FindFirstObjectByType<MapDisplay>()
```
<br>

<u>Next Steps:</u>
-	The next step is creating the world to fall off around the edges to make a central island rather than the world ending abruptly, creating more realism and playability. 
-	I will next apply textures to the world so that it appears more realistic, and the colours will be blended together rather than just the solid colours that are present now.
-	Additionally, a collision mesh will be attached to the Mesh so that objects can interact with it, such as the player being able to walk on the surface of the world rather than just falling through.
-	Lastly, a basic first-person player with a working camera and controller movement will be created so that the player can explore the terrain.

<u>What Still Needs to be Implemented:</u>
-	When the player walks around the world, they will depress the ground slightly by decreasing the Perlin noise value around them, thereby reducing the height.
-	This feature is then applied to an object that will be the AI agent that will traverse the terrain.
-	NavMeshes will be implemented that the AI agents will use to walk between defined points of interest on the simplest route, to increase realism and implicitly guide the player around the world. 

<u>How This Impacts Game Development:</u>
* By being able to follow this tutorial, it shows how simple starting your own game can be and how complex game features don’t have to be daunting. Therefore, if I can show how simple it is to create a basic game, then it might inspire beginners and give them the courage to try creating games. If more people create games, then more diverse, unique, and creative games will be generated. 
* The mesh generation used in the terrain height generation could be implemented in many games, and if Minecraft wanted to appear more realistic, it could implement this triangle mesh algorithm rather than its squares.
