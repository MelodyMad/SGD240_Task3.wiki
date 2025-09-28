**Goal:** Finalise terrain procedural generation and implement a first-person player

<u>What Was Completed:</u>
-	The edges of the map fall off to make a central island so that the player cannot leave from the main area, and so that the world does not suddenly cut off in the middle of a mountain. 
-	The textures imported previously, and images were applied to the world so that it appears more realistic by replacing the previously solid colours.
-	A collision mesh is automatically generated based on the terrain that is procedurally generated, and this is done through the updated Mesh Generator script. This allows the player and other objects to interact with the map and prevents them from falling through it. 
-	A first-person player was created that walks, sprints and jumps around the world with many customisable variables based on the desired player experience.  

<u>Scripts Created:</u>
-	A new branch called First-Person_Player was created from the Advanced_Perlin_Noise_Generation Branch
-	_CameraHolder:_ sets the Camera Holder to the Camera Position and therefore attaches the Camera to the Player.
-	_PlayerCamera:_ applies the x-axis and y-axis mouse input to rotate the Player. 
-	_PlayerMovement:_ takes the keyboard input of a (left), d (right), w (forwards), s (backwards) and moves the Player around the world. The player can jump (space bar), and sprint (left shift) and these key binds are customisable, like the movement and jumping characteristics. There is also ground checking and slope handling applied for a smooth feel of the player.
-	_FallOffGenerator:_ allows for a seamless fall off map by creating a map with values where it is black in the centre, allowing for the map to generate as normal. However, white is generated along the edges, preventing any height generation at the edges, with a gradient between the values to create a smooth transition. This is also a Boolean value that can be turned on or off, and the Fall Off Strength can be customised.
-	A Universal Render Pipeline Unlit Shader was created called Shader, which allows the blending of different textures in the map. There are 5 different textures used that can be changed, which blend together based on their height cut-off value, which can also be customised. 

<u>Objects Created:</u>
-	I created an empty that is called Player and holds a basic capsule called body, which has the PlayerMovement script attached to it. I also have two other empties called Orientation and Camera Position, which are children of Player. These are referred to in the PlayerMovement script
-	Another empty was created called Camera Holder with the CameraHolder script attached. A child of this is the Camer, which is assigned to the player.

<u>Screenshots:</u>
 
<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/2d3b0d2f-da10-4382-b339-74e4ebd7398a" />

<img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/cea3fa85-41ae-42d1-b3ce-e822ed6ac32e" />
(First-person Player)
 
<img width="940" height="410" alt="image" src="https://github.com/user-attachments/assets/60436e1d-a9a9-4281-a39d-893b2303b57e" />

<img width="838" height="677" alt="image" src="https://github.com/user-attachments/assets/7c59d2fb-9eba-4a2c-a3aa-c0c7916b78c1" />

 
<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/a751c370-4948-4dfd-a140-ea09b6f8972a" />
(Mesh Collider)

<br>
<br>

Shader.shader

```
// Blend based on height thresholds
                half4 colour;

                if (height > _RockHeight)
                {
                    float t = smoothstep(_RockHeight, _SnowHeight, height);
                    colour = lerp(rock, snow, t);
                }
                else if (height > _GrassHeight)
                {
                    float t = smoothstep(_GrassHeight, _RockHeight, height);
                    colour = lerp(grass, rock, t);
                }
                else if (height > _SandHeight)
                {
                    float t = smoothstep(_SandHeight, _GrassHeight, height);
                    colour = lerp(sand, grass, t);
                }
                else if (height > _WaterHeight)
                {
                    float t = smoothstep(_WaterHeight, _SandHeight, height);
                    colour = lerp(water, sand, t);
                }

                return colour;
```

<br>

<u>What I Researched:</u>
-	[FIRST PERSON MOVEMENT in 10 MINUTES - Unity Tutorial](https://www.youtube.com/watch?v=f473C43s8nE): This video was a good tutorial that I followed to create a very simple and basic first-person for my game. The player movement does not need to be too involved for this prototype, but in the future, there is potential for more to be implemented for the player.
-	I had to research the different types of textures available on the Unity store and search the web for suitable images to use as textures. 

<u>What I Learned:</u>
-	How simple and quick it is to make a first-person player with basic movement and camera features. 
-	How graphs can be used for many things and how maths can be related to game development
-	That images can be directly used as textures

<u>Decisions Made:</u>
-	I decided to skip the irrelevant tutorials in the playlist to save myself the extra time and effort; however, this has made the later tutorials difficult to follow.
-	I had to decide what YouTube video to follow in implementing a first-person player, and the video I followed was quick and simple.
-	Rather than downloading a texture from the Unity store, I decided to download pictures from Google to be used instead due to the lack of diversity of free nature textures available.

<u>Reflection:</u>
-	A problem I encountered was that the mesh collider was too small compared to the terrain mesh. This was solved by changing the mesh to a scale of 1, 1, 1 and then adding a mesh scale to adjust the size of the mesh.
-	When following the first-person player tutorial, they were using a later version of Unity, and so I had to change rigidBody.velocity to rigidBody.linearVelocity, similarly, rigidBody.drag to rigidBody.linearDamping.

PlayerMovement.cs
```
// Handle drag
        if (grounded)
        {
            rigidBody.linearDamping = groundDrag;
        }
```
```
private void Jump()
    {
        exitingSlope = true;

        // Reset y velocity
        rigidBody.linearVelocity = new Vector3(rigidBody.linearVelocity.x, 0f, rigidBody.linearVelocity.z);

        rigidBody.AddForce(transform.up * jumpForce, ForceMode.Impulse);
    }
```

<br>

<u>Next Steps:</u>
-	When the player walks around the world, they will reduce the height of the ground around them slightly by decreasing the Perlin noise value around them. This feature will be applied to an AI agent that will traverse the terrain.
-	To allow the AI agent to walk between defined points of interest on the simplest route, NavMeshes will be implemented to increase realism and implicitly guide the player around the world. 
-	Invisible walls along the edges of the map will be implemented so that the player cannot fall off the map.


<u>How This Impacts Game Development:</u>

Having access to these publicly available tutorials allows beginners to create simple games and get started. Without these resources, it is difficult for people to get started, and the more people that create games, the more diverse and creative games can be made. I hope that by being able to create this game and show that I followed these YouTube videos will help to inspire others that they can easily create a similar game, and that anyone can achieve this. I hope to show people that it is not too hard, and maybe they can develop from my prototype.