## Game overview
- Player will have to jump or use bullets to stop enemies from hitting the player. 

## Winning and losing
- Player has 3 lives. 1 life is lost each time enemy is touched. Player loses game when it has no more lives. Can replay to improve score.

## User control
- Up key for player to jump. Other directional keys will not be used because the player will be constantly moving forward and cannot move horizontally or vertically except for jumping. 
- Space bar for shooting.

- Play/pause buttons can be pressed to start/stop game. 
- Help button can be pressed if they want to reread instructions

## Sprite behaviour
- Player loops between 4 sprites to give the impression that the player is constantly moving forward. When jumping, the looping will go the 'standing sprite' and pause so that the player doesn't appear to be walking while jumping

## Feedback
- adding sound effects
- status bar to show lives
- play/pause buttons

## What was done in response
- sound effects were added as background music, effect for shooting bullet, and effect for gameover. This makes the game more thrilling and engaging
- a progress bar showing no. of lives left was created. This relates to Nielsen's heuristic of showing system status, and the user can have a visual to cue to no. of lives, in addition to the written number
- play/pause buttons added. Event listeners were used to then run mainloop if play is pressed, and stop mainloop if pause if pressed. Again, this strengthens the game's heuristics by giving users an emergency exit by offering the option to pause.

## Heuristics
1. Visibility of system status - A progress bar visually shows how many lives are left. In addition to this, no. of lives, score, and no. of remaining bullets is show using numbers at the top of the canvas.
2. Match between system and the real world - Instructions are provided in everyday talking language. For example, I have not used jargon like 'array' or 'function'.
3. User control and freedom - Play / pause buttons are available so the user can pause and retstart the game anytime they want
4. Consistency and standards - I have used a traditional layout for the game with standard words like 'score' and 'lives' to describe game elements. Inputs come from space bar for shooting and up key for going upwards, which is a standard used in many games.
5. Error prevention
6. Recognition rather than recall - Standard symbols like play/pause symbols. Same word is used to refer to specific things. e.g. When space bar is pressed, 'bullets' are shot. The word bullets used throughout (it is not replaced by the word ammo or ammunition or shots, etc)
7. Flexibility and efficiency of use - User is able to choose a variety of levels. The level chosen will determine the number of bullets, speed of enemies and the number of enemies.
8. Aesthetic and minimalist design - The only object on the screen is the canvas so it doesn't compete with other things for attention. The game itself is minimalist, with only objects present being the background, player, enemies and bullets (when space bar is pressed)
9. Help users recognize, diagnose and recover from errors - Instruction are provided at start of game. Additionally, help documentation is available by clicking the 'help' button at the bottom of the page
10. Help and documentation - Clear instructions are provided at the start of the game. 

## Code planning

### variables

imgs for player/enemy/background
- var player = new Image();
player.src = "source/url.png"
- var player = new Image();
player.src = "source/url.png"
- var player = new Image();
player.src = "source/url.png"

variables for player properties
variables for player's physical properties
- var playerXpos = num;
- var playerYpos = num;
- var playerSpeed = num;

variables for player properties relating to source image for the generation of changing sprites
- var playerSourceXpos = num;
- var playerSourceYpos = num;


variable for player starting y position used in controlling player movement (stopping player from walking when it is jumping)
- var playerStartYpos = num;

variables for enemy properties
variables for enemy's physical properties
- var enemyXpos = num;
- var enemyYpos = num;
- var enemySpeed = num;


variables for bullet properties
- var bulletStartXpos = num;
- var bulletStartYpos = num;
- var bulletXpos = num;
- var bulletYpos = num;
- var bulletSpeed = num;

variables for total for enemy & bullet, and whether enemy & bullet are being made - used to control how much enemies & bullets appear at the screen
- var totalEnemies = num;
- var makingEnemies = Boolean
- var totalBullets = num;
- var makingBullets = Boolean

arrays for enemy, bullets and player sprites
- var enemies = [];
- var bullets = [];
- var sprites = [];

variable for the sprite the player is currently in
- var spriteNum = num;

variables to reguster whether a key is pressed, based on the previously mentioned key codes
- var upKeyPress = Boolean
- var spaceKeyPress = Boolean

variable for gravity for when player is moving down
- var gravity = num;

variables for controlling speed of enemies
- var maxEnemySpeed = num;
- var minEnemySpeed = num;

variable for level, score, lives and username
- var level = text
- var score = num;
- var lives = num;
- var username = text

variables for counting used and remaining bullets
- var bulletCount=num;
- var bulletsRemaining = num;



### constants

constants for background properties
constants for background physical properties
- const BACKGROUND_X_POS = num;
- const BACKGROUND_Y_POS = num;
- const BACKGROUND_WIDTH = num;
- const BACKGROUND_HEIGHT = num;

constants and variables for player properties relating to source image
- const BACKGROUND_SOURCE_X_POS = num;
- const BACKGROUND_SOURCE_Y_POS = num;
- const BACKGROUND_SOURCE_WIDTH = num;
- const BACKGROUND_SOURCE_HEIGHT = num;

variables and constants for player properties
constants and variables for player's physical properties

- const PLAYER_HEIGHT = num;
- const PLAYER_WIDTH = num;

constants and variables for player properties relating to source image for the generation of changing sprites
- const PLAYER_SOURCE_WIDTH = num;
- const PLAYER_SOURCE_HEIGHT = num;

variables and constants for enemy properties
constants and variables for enemy's physical properties
- const ENEMY_SIZE = num;

constants and variables for player properties relating to source image for the generation of changing sprites
- const ENEMY_SOURCE_X_POS = num;
- const ENEMY_SOURCE_Y_POS = num;
- const ENEMY_SOURCE_WIDTH = num;
- const ENEMY_SOURCE_HEIGHT = num;

constants for bullet properties
- const BULLET_SIZE = num;

constants for road image
- const ROAD_WIDTH = num;
- const ROAD_HEIGHT = num;
- const ROAD_Y_POS =num;
- const ROAD_X_POS = num;

constants for key codes used in registering player input for movement and shooting bullets
- const UP_KEY = num;
- const SPACE_KEY = num;

constant for the total number of sprites and variable for the sprite the player is currently in
- const SPRITES = num;

### functions
**_need to complete_**
- playerMove() {
if up key is pressed and player is in the canvas, decrease y pos by speed (so moves upwards)
if up key is not pressed and player is in the canvas, increase y pos by gravity, and increase gravity by 0.4 (so accelerates downwards)
if player goes below canvas, bring it back to starting position 
}

- enemyMove(){}
- bulletMove(){}
- makeBullets(){}
- makeEnemies(){}
- drawEnemies(){}
- drawBullets(){]
- keyPressed(evt){}
- keyReleased(evt){}


## Relevant implications

**_need to complete_**

## Development of game using images

development process is explained in GitHub tickets (in projects space) and commits

![1](https://user-images.githubusercontent.com/80649645/197664947-33c91370-4ba0-49e9-8c77-2768190b02ce.PNG)
![2](https://user-images.githubusercontent.com/80649645/197664969-839e43df-590a-4f38-8b3f-ac3cf111009b.PNG)
![3](https://user-images.githubusercontent.com/80649645/197664980-c9d5860e-10fa-44f3-b640-f75e06f93a18.PNG)
![4](https://user-images.githubusercontent.com/80649645/197664992-77d8fe9f-9809-4cfb-ab03-0cc675f37a01.PNG)
![5](https://user-images.githubusercontent.com/80649645/197664999-cacda0d3-66e6-4406-ac55-170ad2b7d9b3.PNG)
![6](https://user-images.githubusercontent.com/80649645/197665007-7dda790c-6818-4ec7-9dd9-c93674c2a483.PNG)
![7](https://user-images.githubusercontent.com/80649645/197665014-4d68e591-c2d5-4512-8a25-c8da7c90eb27.PNG)
![8](https://user-images.githubusercontent.com/80649645/197665026-aef80264-f462-40f7-8f9c-7d56cb783d47.PNG)
![9](https://user-images.githubusercontent.com/80649645/198958537-1022737a-042e-48e2-93c7-bbf053249ef1.PNG)
