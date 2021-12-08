# Terrene Game Specification

## Details

### Controls
The user will control the character with the arrow keys and press other keys to interact with the world (talking to NPC's, interacting with items, etc.). The space key will allow the player to attack, swinging their sword in whatever direction they are facing in a semicircle. The Z key will be used to talk to NPC's or interact with objects in the world. The ESC key pauses the game, and the X key allows the player to traverse the zones in the game. The C key allows the player to enter cheat mode.
 
### How Scoring Works
The score will increase with certain items found as well as the amount and type of enemies killed. As the difficulty is increased, the amount of points per enemy killed will increase as well. For example, killing a Grunt will award the player 100 points. Killing a Wizard will award the player 500 points. Finally, killing a Juggernaut will award the player 1000 points. Picking up a collectable item will yield a different score value based on the zone the player finds the item in. The score will be tracked in a corner of the screen and displayed as a final score when the player is defeated. A high score screen will be available to the player on the starting screen and after they die.

### Difficulty Levels
The first difficulty tier is easy. In this tier the player will have the ten hearts of health, Grunts will have only two hearts of health, Wizards will have one heart of health, and Juggernauts will have five hearts of health. Along with the decreased health, the enemies will also move slower to make it easier for the player to hit them and dodge their attacks. Harder types of enemies will rarely spawn into the world. 

The next tier is medium difficulty. This could be considered the default level for Terrene. In this tier the player will have eight hearts of health. Grunts will have three hearts of health, Wizards will have two hearts of health, and Juggernauts will have seven hearts of health. Stronger enemies will spawn into the world at a reasonable rate.

The last tier of difficulty, hard presents the largest challenge to the player. In this tier, the player has five hearts of health. while the enemies have large amounts of health. Grunts will have four hearts of health, Wizards will have three hearts of health, and Juggernauts will have ten hearts of health The enemies will move toward the player at a rapid pace. Finally, in the hard tier stronger types of enemies will spawn more frequently to create a challenge for the player.

### Player Progression in the World
There are no "levels" in Terrene, but there are different sections of the world. The world consists of 10 zones that the user can explore, but cannot go past the borders on the edge of the world. The zone that the player is in will be tracked on screen so that the user has reference of where he is in the world. While exploring this world, the user will periodically be given notifications on locations of enemy spawns. 

### Cheat Mode
Cheat mode will allow the player to interact with the world without being able to be defeated. It will simply not allow the players health value to be changed, and the players damage will be boosted to the point where every enemy is killed in one hit. This mode can be toggled in game by pressing the C key.

### Computer Enemies
All enemies in the world will default to a patrolling state. In this state they will simply walk back and forth waiting for the player to enter their field of vision. Once the player has entered their distance, each enemy will enter their specific attack state.

Grunt type enemies will simply charge towards the player, attacking once they get close. When the player attacks and hits a Grunt, the enemy becomes halted in its place for a brief moment.

Wizard type enemies will attempt to keep a certain distance from the player when they are not firing a projectile. Once a Wizard shoots a projectile at the player, they will enter a recharge state where they will stand still for one second before entering their attack state again.

Juggernaut type enemies will slowly approach the player attacking once they are close enough. Once the Juggernaut has landed an attack, it will enter a frenzy state where it's speed is dramatically increased to rush the player. After the Juggernaut reaches the player it enters its regular attack state again. The frenzy state will only trigger if the Juggernaut is in its attack state and its frenzy cooldown has reached 0.

## Visual Assets
#### Player
![Player-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/PNG/Player-Front-Stationary-128x128.png)
![Plyer-Back](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/PNG/Player-Back-Stationary-128x128.png)
![Player-Left](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/PNG/Player-Left-Stationary-128x128.png)
![Player-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/PNG/Player-Right-Stationary-128x128.png)  
<br>
![Player-Front-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Front-Walking-128x128.gif)
![Player-Back-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Back-Walking-128x128.gif)
![Player-Left-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Left-Walking-128x128.gif)
![Player-Right-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Right-Walking-128x128.gif)
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Front-Attack-128x192.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Back-Attack-128x128.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Attack-Left-128x128.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Right-Attack-128x128.gif"/>
<br>
![Player-Death](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Player/GIF/Player-Death-128x128.gif)
<br>

#### Grunt
![Grunt-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/PNG/Grunt-Front-Stationary-128x128.png)
![Grunt-Back](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/PNG/Grunt-Back-Stationary-128x128.png)
![Grunt-Left](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/PNG/Grunt-Left-Stationary-128x128.png)
![Grunt-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/PNG/Grunt-Right-Stationary-128x128.png)
<br>
![Grunt-Front-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/GIF/Grunt-Front-Walking-128x128.gif)
![Grunt-Back-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/GIF/Grunt-Back-Walking-128x128.gif)
![Grunt-Left-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/GIF/Grunt-Left-Walking-128x128.gif)
![Grunt-Right-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/GIF/Grunt-Right-Walking-128x128.gif)
<br>
![Grunt-Death](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Grunt/GIF/Grunt-Death-128x128.gif)
<br>

#### Juggernaut
![Jugg-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/PNG/Jugg-Front-Stationary-192x192.png)
![Jugg-Back](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/PNG/Jugg-Back-Stationary-192x192.png)
![Jugg-Left](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/PNG/Jugg-Left-Stationary-192x192.png)
![Jugg-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/PNG/Jugg-Right-Stationary-192x192.png)
<br>
![Jugg-Front-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Front-Walking-192x192-100ms.gif)
![Jugg-Back-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Back-Walking-192x192-100ms.gif)
![Jugg-Left-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Left-Walking-192x192-100ms.gif)
![Jugg-Right-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Right-Walking-192x192-100ms.gif)
<br>
![Jugg-Front-Attack](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Front-Attack-192x192.gif)
![Jugg-Back-Attack](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Back-Attack-192x192.gif)
![Jugg-Left-Attack](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Left-Attack-192x192.gif)
![Jugg-Right-Attack](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Right-Attack-192x192.gif)
<br>
![Jugg-Death](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Jugg/GIF/Jugg-Death-192x192.gif)
<br>

#### Wizard
![Wizard-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/PNG/Wizard-Front-Stationary-128x128.png)
![Wizard-Back](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/PNG/Wizard-Back-Stationary-128x128.png)
![Wizard-Left](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/PNG/Wizard-Left-Stationary-128x128.png)
![Wizard-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/PNG/Wizard-Right-Stationary-128x128.png)  
<br>
![Wizard-Front-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Front-Walking-128x128.gif)
![Wizard-Back-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Back-Walking-128x128.gif)
![Wizard-Left-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Left-Walking-128x128.gif)
![Wizard-Right-Walking](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Right-Walking-128x128.gif)
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Front-Attack-128x128.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Back-Attack-128x128.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Left-Attack-128x128.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Right-Attack-128x128.gif"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Projectile-128x128.gif"/>
![Player-Death](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Wizard/GIF/Wizard-Death-128x128.gif)
<br>

#### NPC
![NPC-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/NPC/PNG/NPC-Front-Stationary-128x128.png)
<br>

#### UI
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-StartBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-AboutBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HighscoresBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HelpBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-CreditsBtn1-312x80.png" width="156"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-StartBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-AboutBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HighscoresBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HelpBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-CreditsBtn2-312x80.png" width="156"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-SubmitBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-BackBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-EasyBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-MediumBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HardBtn1-312x80.png" width="156"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-SubmitBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-BackBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-EasyBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-MediumBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-HardBtn2-312x80.png" width="156"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-ResumeBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-SaveBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-LoadBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-QuitBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-PauseBtn1-80x80.png" width="40"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-ResumeBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-SaveBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-LoadBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-QuitBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-PauseBtn2-80x80.png" width="40"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-YesBtn1-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-NoBtn1-312x80.png" width="156"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-YesBtn2-312x80.png" width="156"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/UI-NoBtn2-312x78.png" width="156"/>
<br>



#### Objects
![Diagonal-Sign-Left](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-DSign-Left-64x64.png)
![Diagonal-Sign-Right](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-DSign-Right-64x64.png)
![Sign-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-FSign-64x64.png)
![Gravestone](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-Gravestone-64x64.png)
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Coin/GIF/Coin-68x68.gif"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/EasterEggs/PNG/Snail-64x64.png"/>
<br>
![Gate-Arch](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-GateArch-256x256.png)
![Gate-Posts](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-GatePosts-256x256.png)
![Horizontal-Fence](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-HFence-256x256.png)
![Vertical-Fence](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-VFence-256x256.png)
<br>
![Tree](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-Tree-256x256.png)
![Tree-Stump](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-Stump-256x256.png)
![Well](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-Well-256x256.png)
<br>
![House-Front](https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Objects/PNG/Objects-House-Front-512x512.png)  
<br>
#### Health
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/10-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/9-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/8-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/7-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/6-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/5-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/4-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/3-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/2-hearts.png"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/UI/PNG/1-hearts.png"/>
<br>
<br>

#### Help Menu
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Move-156x88.png" />
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Attack-156x88.png" />
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Interact-156x88.png" />
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Travel-156x88.png" />
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Pause-156x88.png" />
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/Help/PNG/Help-Cheat-156x88.png" />

#### World Map
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-LumberYard-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-ForestEdge-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-WheatField-1440x900.png" width="180"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-RunDown-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-VillageSquare-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-Lake-1440x900.png" width="180"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-GrassyPlains-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-Pathways-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-Graveyard-1440x900.png" width="180"/>
<br>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/empty.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/World-StartArea-1440x900.png" width="180"/>
<img src="https://github.com/bjucps209/fall2021-team1/blob/main/src/Final%20Assets/World/PNG/empty.png" width="180"/>
<br>

![Game Logo](https://cdn.discordapp.com/attachments/904446708031828048/904553427584036964/Final_Logo.png)
