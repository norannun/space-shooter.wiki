Space Shooter v1.0

First Stable Version of the Game

This game was developed throughout the Udemy [сourse](https://www.udemy.com/course/the-ultimate-guide-to-game-development-with-unity/?couponCode=OF83024A) by Jonathan Weinberger.

It features:

- Main Menu
- Core mechanics:
    - Movement
    - Shooting
    - Health Points
    - Power-ups
    - Collisions
    - Enemy and Power-up spawning
    - Random and increasingly challenging enemy spawns
    - Waves (Levels)
- Music and Sounds
- Animations
- Post Processing applied
- Pause Menu
- And more

What I personally implemented:

1. Spawn System Redesign. The system from the course had a characteristic that I didn't like—collisions of spawning objects. I tried a different approach: dividing the screen into predefined positions across the width and assigning them when available. Once a position is taken, it is freed up after a few seconds (assuming the objects will move downward). If all positions are occupied, the object will not appear until a spot becomes free.
2. Object Pools. Instantiating and destroying objects puts a heavy load on the system. I used pools for enemies, projectiles, power-ups, and sounds. The sound pool moves the object with the required component to the specified playback location and plays the requested sound. The power-up pool is mostly implemented in the scene and contains their objects.
3. Pause Menu. Pauses the game. From here, you can resume the game or return to the main menu.
5. High Score Display in the Main Menu. It works via Player Prefs. There is also an option to exit the game.
6. And more...

Throughout the development process, I spent a lot of time optimizing and trying to bring the game to its best form. This is where I was introduced to the Singleton pattern, Player Prefs, C# events, Generics, and much, much more.

***

Main Menu
![main_menu](https://github.com/user-attachments/assets/441daade-fd06-4326-88a2-dff85a90f2d3)

Level Start
![level_start](https://github.com/user-attachments/assets/71e70381-da53-4d45-b5e6-64cc6e7a0417)

Process
![process_0](https://github.com/user-attachments/assets/d4ae4396-eeed-4fa3-8bd3-494fd6710adc)
![process_2](https://github.com/user-attachments/assets/774db19d-c685-49dd-9670-ea66f12b9185)
![process_2](https://github.com/user-attachments/assets/69d65f10-d0ce-4ef9-a9a7-aa7743b185f1)

Pause Menu
![pause_menu](https://github.com/user-attachments/assets/293bbdab-1999-4e33-b33c-5f04a95d5094)

***
