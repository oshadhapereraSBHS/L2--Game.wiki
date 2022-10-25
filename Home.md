## Game overview
- Player will have to jump or use bullets to stop enemies from hitting the player. 

## Winning and losing
- Player has 3 lives. 1 life is lost each time enemy is touched. Player loses game when it has no more lives. Can replay to improve score.

## User control
- Up key for player to jump. Other directional keys will not be used because the player will be constantly moving forward and cannot move horizontally or vertically except for jumping. 
- Space bar for shooting.

## Sprite behaviour
- Player loops between 4 sprites to give the impression that the player is constantly moving forward. When jumping, the looping will go the 'standing sprite' and pause so that the player doesn't appear to be walking while jumping

## Feedback

## What was done in response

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


Relevant implications