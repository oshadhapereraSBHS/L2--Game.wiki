Notes and examples on the game development process, trialling, debugging, and iterative improvements can be found in the GitHub Wiki, commits, project tickets and issues section (all issues are marked as closed). Notes are also written on the .html source file.


## Game overview
- Player will have to jump or use bullets to stop enemies from hitting the player. Aim is to survive as long as possible.

### Winning and losing
- Player has 3 lives. 1 life is lost each time enemy is touched. Can use bullets to shoot enemy. No of bullets available will depend on level chosen, and player will get 2 extra bullet for every coin collected. Player loses game when it has no more lives. Can replay to improve score.

### User control
- Up key for player to jump. Other directional keys will not be used because the player will be constantly moving forward and cannot move horizontally or vertically except for jumping. 
- Space bar for shooting.

- Play/pause buttons can be pressed to start/stop game. 
- Help button can be pressed if they want to reread instructions
- New player button can be pessed to delte data e.g. username, highscore, stored in local storage

### Sprite behaviour
- Player loops between 4 sprites to give the impression that the player is constantly moving forward. When jumping, the looping will go the 'standing sprite' and pause so that the player doesn't appear to be walking while jumping
- Other objects include the road and background that is drawn using a drawImg(src,x,y,w,h) function - these objects will not move
- Bullets drawn using colorRect(x,y,w,h,c) function - moves left horizontally
- Enemy and coin images are drawn as objects in an array - moves right horizontally

## Feedback
- adding sound effects
- status bar to show lives
- play/pause buttons
- use a dropdown menu for level (since it uses less user input than typing in)
- a new player button
- cancel button for more user freedom

### What was done in response
- sound effects were added as background music, effect for shooting bullet, and effect for gameover. This makes the game more thrilling and engaging
- a progress bar showing no. of lives left was created. This relates to Nielsen's heuristic of showing system status, and the user can have a visual to cue to no. of lives, in addition to the written number
- play/pause buttons added. Event listeners were used to then run mainloop if play is pressed, and stop mainloop if pause if pressed. Again, this strengthens the game's heuristics by giving users an emergency exit by offering the option to pause.
- I had initially used prompts to get inputs for username and levels. However, js prompts do not allow the use of a dropdown menu - the only option is to get an input field. I also could not have a dropdown menu on the canvas because the canvas is a bitmap and does not allow html dom elements. So I made three divs, one for the canvas, one for the username field, one for the levels field. Then I positioned them in the same cell using .css grids. Then, I used document.getElementById('id').style.display to change each of these displays from none to grif based on which stage of the game the user was in. Now, since the levels field was not on the canvas, I could use html to make a dropdown menu.
- A new player button was added, with an onlick function remove items from localStorage when pressed.
- An exit button was added to the top of the canvas, that the user can press at any stage of the game.

### Heuristics
1. Visibility of system status - A progress bar visually shows how many lives are left. In addition to this, no. of lives, score, and no. of remaining bullets is show using numbers at the top of the canvas.
2. Match between system and the real world - Instructions are provided in everyday talking language. For example, I have not used jargon like 'array' or 'function'.
3. User control and freedom - Play / pause buttons are available so the user can pause and retstart the game anytime they want. A cancel button is evailable to stop the game at any time.
4. Consistency and standards - I have used a traditional layout for the game with standard words like 'score' and 'lives' to describe game elements. Inputs come from space bar for shooting and up key for going upwards, which is a standard used in many games.
5. Error prevention - Alerts were used to tell the use to enter a username if they did not enter one and tried to press submit. A dropdown menu was used so that little input is used from the user - Not getting text input leaves less room for error (otherwise, the user can type 1 instead of easy, which would not work, etc)
6. Recognition rather than recall - Standard symbols like play/pause symbols. Same word is used to refer to specific things. e.g. When space bar is pressed, 'bullets' are shot. The word bullets used throughout (it is not replaced by the word ammo or ammunition or shots, etc)
7. Flexibility and efficiency of use - User is able to choose a variety of levels. The level chosen will determine the number of bullets, speed of enemies and the number of enemies.
8. Aesthetic and minimalist design - The only object on the screen is the canvas so it doesn't compete with other things for attention. The game itself is minimalist, with only objects present being the background, player, coins, enemies and bullets (when space bar is pressed)
9. Help users recognize, diagnose and recover from errors - Instruction are provided at start of game. Additionally, help documentation is available by clicking the 'help' button at the bottom of the page
10. Help and documentation - Clear instructions are provided at the start of the game. Help button at bottom of canvas can be used to reread the instructions.

## Code planning

### variables

imgs for player/enemy/background
- var player = new Image();
player.src = "source/url.png"
- var player = new Image();
player.src = "source/url.png"
- var player = new Image();
player.src = "source/url.png"
- var coin = new Image();
coin.src = "source/url.png"

sounds for music/sound effects
- var bulletSound = document.createElement("audio")
bulletSound.src = "bulletsound.mp4"
- var music = document.createElement("audio")
music.src = "music.mp4"
- var gameOver = document.createElement("audio")
gameOver.src = "gameover.mp4"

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
- var makingEnemies = false
- var totalBullets = num;
- var makingBullets = false
- var totalCoin = num;
- var makingCoins = false;

arrays for enemy, bullets and player sprites
- var enemies = [];
- var bullets = [];
- var sprites = [];
- var coins = [];

variable for the sprite the player is currently in
- var spriteNum = num;

variables to reguster whether a key is pressed, based on the previously mentioned key codes
- var upKeyPress = false;
- var spaceKeyPress = false;

variable for gravity for when player is moving down
- var gravity = num;

variables for controlling speed of enemies and coins
- var maxEnemySpeed = num;
- var minEnemySpeed = num;
- var maxCoinSpeed = num;
- var minCoinSpeed = num;

variable for level, score, lives and username
- var level = text
- var score = num;
- var lives = num;
- var username = text

variables for counting used and remaining bullets
- var bulletCount=num;
- var bulletsRemaining = num;

variable for checking whether play or pause is pressed
- var playGame = false;

varible for checking whether username and level is entered
- var validUsername = true;
- var validLevel = true;

variable for checking whether game ended
- var gameStopped = false;

variable for checking whether only the exit button should be displayed (e.g. when entering username, the play/pause buttons are hidden)
- var displayExit = false;

variable for checking whether play button was pressed
- var playButtonPressed = false;

variable for checking whether user chose to replay game
- var replay = false;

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

constants and variables for coin properties relating to source image
- const ENEMY_SOURCE_X_POS = num;
- const ENEMY_SOURCE_Y_POS = num;
- const ENEMY_SOURCE_WIDTH = num;
- const ENEMY_SOURCE_HEIGHT = num;

variables and constants for coin properties
constants and variables for coin's physical properties
- const COIN_SIZE = num;

constants and variables for coin properties relating to source image
- const COIN_SOURCE_X_POS = num;
- const COIN_SOURCE_Y_POS = num;
- const COIN_SOURCE_WIDTH = num;
- const COIN_SOURCE_HEIGHT = num;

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

- setInterval(function(){
increase score by 1 every 0.5 seconds if playgame == true and lives > 0
})

- window.onload = function(){
run mainloop 20 times per second
ask username
if username is not entered, ask again
ask level
convert entered string into lowercase for checking whether valid level was entered
if level is not entered, ask again
change total enemies, enemy speeds and total bullets based on level
alert instructions
}

- help (){
reshow instructions if help button is pressed, using innerHTML
}

- makingEnemies(){
set enemy properties
create enemy object with those properties
push enemy objects into bullets array
}

- makingCoins(){
set coin properties
create coin object with those properties
push coin objects into bullets array
}

- makingBullets(){
set bullet properties
create bullet object with those properties
push bullet objects into bullets array
}

- progress(){
draw a red and grey rectangle to create a status bar. the length of each rectangle will be based on the no. of lives left
}

- playerMove() {
if up key is pressed and player is in the canvas, decrease y pos by speed (so moves upwards)
if up key is not pressed and player is in the canvas, increase y pos by gravity, and increase gravity by 0.4 (so accelerates downwards)
if player goes below canvas, bring it back to starting position 
make new multidimensional array that will have each sprite as an element, and loop through it
first element of each element is the source x pos of player img
second element of each element is the source y pos of player img
when player is jumping, switch back to sprite number 1
}

- reload(){
if lives are not left, ask whethery they want to play again
if yes, reload page and set lives to 3
if no, display thanks message and remove play/pause buttons
}

- calculateHighScore(){
set highscore to 0 and store it in local storage
if new score is higher than stored value, update highscore to new value
}

- calculateBulletsRemaining(){
if bullets are left, calculate how many are left using totalBullets - bulletCount
if none are left, display zero
}

- keyPressed(evt){
if evt.keycode is for up key, then upKeyPress = true
if evt.keyCode is for space key and play button is pressed, then spaceKeyPress = true, make bullets, increase bullet count by 1, and play sound effect
}

- keyReleased(evt){
if evt.keyCode is for up key, then upKeyPress = false
if evt.keyCode is for space key, then spaceKeyPress = false
}

- pause(evt){
if pause button pressed, playGame = false;
}

- play(evt){
if play button pressed, playGame = true
}

- playerAnimation(){
const for frame rate
set playerSourceXpos to the x value given by the for condition
set playerSourceYpos to the y value given by the for condition
change spriteNum by frame rate
when the loop has gone through all sprites, switch back to first sprite
}

- enemyMove(){
for each enemy in enemies array
increase enemy x pos by enemy speed
when enemy goes out the canvas, move it back to starting position, and randomise its y position and speed
when enemy is touching player, (so overlapping either horizontally or vertically) move it back to starting position, and randmise its y position and speed
}

- coinMove(){
for each coin in enemies array
increase coin x pos by enemy speed
when coin goes out the canvas, move it back to starting position, and randomise its y position and speed
when coin is touching player, (so overlapping either horizontally or vertically) move it back to starting position, and randmise its y position and speed
}

- bulletMove(){
for each bullet element in bullets array
increase bullet x pos by bullet speed
if the bullets go out the canvas, delete that bullet element
for each enemy element
if enemy is touching bullet, move that enemy out of the canvas and randomise its y pos and speed. Also take bullet out of the canvas so it will be deleted
remove undefined (e.g. deleted) enemy elements from their array
}

- drawEnemies(){
drawing enemy images by using the syntax defined in drawImg function - source, sprite X position, sprite Y position, sprite width, sprite height, source x position, source y position, source width, source player
}

- drawBullets(){
function for drawing bullet sprites using the same syntax as above
}

- drawCoins(){
function for drawing coin sprites using the same syntax as above
}

- mainloop(){
draw background image
pasue background music
if lives are left
add event listeners for play/pause/help buttons
draw player and road
use canvasContext to add text and shadows
draw status bar and enemy objects
if makingEnemies == true, make enemy objects for each element in array
if play button is pressed, play background music
event listeners for pressing space and up key
calculate remaining bullets, move player and enemy, animate player
if bullets are left, move bullets, draw bullets imgs and make bullet objects if makingBullets id true
if lives are not left
play game over music
calculate high score
add game over text
}

- function reload() {
if player chooses to play again (when asked using a confirm prompt), then ask level and start playing game when level is chosen
otherwise, show thank you message and stop game
}

- function submitLevel(){
focus cursor on to level button
set player, enemy and coin positions to default values
change bullets number, enemy numbers and enemy speeds based on level chosen
show instructions
show game canvas
}

- function showExit(){
if game is at username or level fields, do not show play/pasue buttons - only show exit button
}

- function submitUsername(){
focus cursor onto input field
ask for username
show alert asking for username if null value is entered
when valid value is entered, show levels field
}

- function deleteData (){
show confirm prompt to make sure user did not press delete by mistake
if ok is pressed, delete data stored in local storage
}

- function progress() {
draw two rectangles (one red and one grey) and change their size based on no of lives left
}

## Trialling/Changing
All of the trialling done with coding approaches and game elements are explained in tickets under the planning section in the projects tabs. As a summary:
- All of the images used such as the background, player and enemy were reworked from coloured rectangles, as images would provide more aesthetic quality.
- At the start, I added a limit to the number of bullets that a user can use. The idea was that the user would get less bullets as they progressed up the levels. But feedback from people who played my game said that they would like more bullets, especially in higher levels. So I added a new element: coins. There are two coins on the scrren at any time, and collecting a coin boosts the number of bullets by 5.
- Nielsen's heuristics were considered throughout the development process, and this resulted in adding play/pause buttons and help buttons. When adding pause/play buttons I updated functions to make sure that when pause was pressed, the score counting was paused, bullets cannot be shot and the player and enemies can't move 
- Different coding approaches were tried out (these are explained in the tickets). An example is using an event listener to check whether the help button was pressed rather than using an onclick function. This was because I needed to alter a seperate paragraph element when the button was clicked.
- As shown below in the images section, the player was not animated at first. Animating was done to make it more dynamic and engaging.
- Rather than using a javascript function that would automatically calculate the status bar's length based on the number of lives, I used the simpler approach of using colorRect to draw two seperate rectangles 'fused together' by modifying their x and y positions. The rectangles would then alter their length based on the no. of lives.
- Feedback from teacher mentioned that having a dropdown menu to enter level, rather than an input field would reduce room for error. A new branch was created to test and trial different approaches to do this. I had previously used js prompts to ask the user to enter a level. JS prompts have a description field and an input field - this cannot be changed, so it does not allow dropdown menus. I considered adding a dropdown menu on the canvas but since it is a bitmap, it does not allow html dom elements. So I created three divs, one for the game canvas, one for the username field, one for the levels field. Using css grids, I placed them into the same cell. Then using document.getElementById("id").style.display, I changed each of these divs' display from grid to none based on which stage of the game the user was in. This way, since the levels field was not in the canvas, and was coded on the html body, I was able to usea dropdown menu.
- I considered changing the default "ip address:port number says" format displayed by js alert and prompts. I did not how to do this using javascript and all of the resources I searched online mentioned that this could not be changed using javascript as this was a built-in security feauture (it is built to show the website address in the case where a website shows alerts/prompts to its users). One website mentioned that VBScript programming language has an option to change the alert title, however this requiredl earning VBSCript and coding a new file using VBScript, so I decided to not change it.

- *The tickets under the planning page in the projects tab might not load when it is clicked on for the first time. Please reload the page again as there quite a few tickets in that page, and the page usually works when it is refreshed.

## Relevant implications

### Functionality
- Functionality refers to the game running smoothly without bugs and without confusing the user at any stage of the game. I have tried to make the game fully functional, starting from the use of alerts to provide game instructions. A help button is provided below the canvas for the player to reread the instruction anytime they want to make sure they are not confused about the game rules. I have tested boundary cases (such as with the no. of lives and no. of remaining bullets) to make sure they worked correctly. I also tested input fields (username, levels, etc) by entering a variety of values such as text, numbers and null values to make sure they worked correctly - for example, the username field accepts any input except null values, in which case an alert is used to ask the user again. Collisions (e.g. player-enemy, player-coin, bullet-enemy, bullet-coin) to make sure there were no errors. In addition to that, I have used as less input as possible from the user - e.g. using a dropdown menu instead of a input field means the user must choose one of the three available levels, and there is less chance of errors happening due to users entering wrong values. Greater than or equal to, and less than or equal to symbols were used rather than using a equal to symbol to make sure all boundary cases were caught (e.g. when deleting enemies going out of canvas). The game was played multiple times using different difficulty settings and choosing different options (such as pressing cancel or providing null values for inputs, trying to shoot even after bullets are used up) to make sure there were no bugs - this was done by me, my teacher, sister and a couple of friends. Providing clear instructions (which I have done through js alerts and through the help button) and making sure there are no errors means the player will have a good user experience, and might return to play the game again. Each element of the game such as the status bar, and the endscreen, were checked seperately to make sure they functioned correctly in all contexts. A play, pause and exit button was added to give the user more freedom so they could pause the game at any point and start playing again. To maintain the correct processes when pause is pressed, I had to make sure the score counting was paused, bullets cannot be shot and the player and enemies can't move when pause is pressed. Again, each element was tested while pause was pressed, and while play was pressed. I tested each element in the game and documented them in a testing log and also checked that the game as a whole works correctly without bugs. The file including .html, .css, and .js files were validated on https://validator.w3.org/ (for html), https://jigsaw.w3.org/css-validator/ (for css) and https://beautifytools.com/javascript-validator.php (for js). to further make sure there were no errors in the code. Ultimately, through improving functionality, it is hoped that current users of the game would have a good user experience and would come back to play it again, and that they would recommend the game to others, which would attract even more users. If the game was not functional and made the users confused/frustrated, this would cause current and potential users to stop using the game.


### Aesthetics
- Aesthetics is the visual aspect of the game, and a visually pleasing game would make the users more interested in the game, and might attract new users who are browsing different games. Aesthetics is an important element of user interface because it is often a factor that would separate a quickly made, poorly designed game from a game to which a lot of time and effort was put in. In terms of aesthetics, I considered minimalism and contrast. The canvas (and the objects in it) is centred on the screen, and its larger size and darker colours makes it the dominant object on the screen. This, along with the absence of other bright/large elements in the background, means the game elements do not need to compete with any other elements on the screen. I have tried to stop the game canvas from being overcrowded by reducing enemy and coin image sizes, and by deciding to not add any further elements apart from the player, enemies, coins and bullets. In terms of contrast, the canvas is darker coloured, compared with the white coloured screen, so attention is given to the canvas only. The background is a low-resolution image compared to the player, coins and enemies, in order to make the player, coins and enemies stand out. The text used was white coloured to contrast against the darker canvas (so they are clearly seen), and while playing, the text size is displayed at quite a small size so it doesn't compete with the player/enemy/bullets. When displaying the username and level fields, those field needed to take the user's attention, so I have used large dark text, with a translucent white background to contrast against the text. In addition to considering contrast and minimalism, I have tried to make the game visually pleasing and unique by using custom fonts and creating my own images using Adobe Photoshop and Pixilart. I also used .css to add paddings and margins, and change font sizes (larger text for headings, smaller text for in-game text) to make sure everything was clear and not crowded against one another, and I also used a grid layout to organise elements on the canvas in a visually pleasing way - this was a better approach than using the default block and inline-block display styles because the grid layout allowed me to organise elements into rows and columns. Again, through the effective use of minimalism and contrast, I hoped to improve the aesthetics of the game to retain existing users and attract new users to the game. 

## Evaluation of using project planning and version control methods
Firstly, I used the Wiki section of GitHub for 3 purposes: plan the game in a general way (e.g. game overview, player goals, sprite movements), then list out the steps in the form of variables and functions, and then finally discuss the development process. The initial planning stage was useful in getting an idea of the game what my coding approach would look like. For example, because I knew I was going to have a player avoiding enemies coming at them, I decided to first code a player image, then an enemy image, then add movements, then look at collisions, etc. The next part of listing out rough ideas of the functions and variables needed was useful in actually planning what the specific function would do, and then coding it in the .html file based on my plan. Here, the projects section of GitHub was used to break complex functions into smaller parts then complete each ticket, test for bugs, commit the updated file and re-evaluate. Having these smaller steps was instrumental in tackling complex function like player animations - rather than figuring out how to animate the player in one go, I broke it down into making a multidimensional array, defining source x and y positions by looping through the array, changing the x and y pos of the spritesheet based on those values, setting spriteNum back to zero when it reached the end of the array, etc. This also allowed to me to fix bugs, trial different approaches and improve those smaller steps, which resulted in a better outcome for the game. The tickets also allowed to me to re-evaluate what I have done, and decide whether I should improve an aspect more - and essentially look at the specific improvement I had done and how it contributed to making the game better as a whole. Since each DTC period was 1 hour long, and some aspects of the game (such as player animation, which required a couple of periods) needed more time than that, the tickets were useful for me to have better time management because I could look at the tickets and continue completing them rather than trying to remember where I left off the previous day. The issues section was also useful in marking bugs in the code - writing down the issue and what caused it, then how I fixed it. I committed filed after completing each 1-2 tickets. This way I could view older and newer versions of the file against each other and look at whether the improvements I had done had actually made the game better. This step was also important because I had an online backed-up copy of the file in case I lost the original source file - at one point, when I was trying to add a dropdown menu, I deleted a previously used section of the code that coded for js alerts since they were no longer needed. However, I had not noticed that the section of code had also contained another function that I needed for the updated version of the game. Through GitHub, I was able to view the last uploaded file, and reverse this error. I also created branches when trialling new components, such as the bullets, which was an idea I got later in the game. Here, I created a new branch for the bullet and worked on that branch. Then I looked at the older and newer versions of the file and decided that adding the bullets made the game more interesting and dynamic, so I merged the bullet branch on to the main branch. Using branches like this was useful when trialling different approaches and then choosing the best way, which would then be merged to the main branch.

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
![10](https://user-images.githubusercontent.com/80649645/200478686-e2efdde7-c629-4b87-bcd6-a5de803adceb.png)

## Links

- Commits https://github.com/oshadhapereraSBHS/L2--Game
- Planning (tickets) https://github.com/oshadhapereraSBHS/L2--Game/projects/1
- Wiki https://github.com/oshadhapereraSBHS/L2--Game/wiki
- Issues https://github.com/oshadhapereraSBHS/L2--Game/issues?q=is%3Aissue+is%3Aclosed
- Pull requests (opening/closing branches) https://github.com/oshadhapereraSBHS/L2--Game/pulls?q=is%3Apr+is%3Aclosed

Note:
Please refresh the page if the planning page (which is shown under the projects tab under the heading projects (classicl) at https://github.com/oshadhapereraSBHS/L2--Game/projects/1) shows up empty. There are quite a few tickets created, and they will show up once the page is refreshed (sometimes it doesn’t work properly for some reason).

## Validation

- index.html
![2022-11-09](https://user-images.githubusercontent.com/80649645/200768347-248f97fd-b1bf-4087-8112-f3787b2d3769.png)

- styles.css
![2022-11-09 (1)](https://user-images.githubusercontent.com/80649645/200769607-3fa604eb-52ec-4e8e-9c48-3da3cc1a8ad9.png)

- main.js
![2022-11-10](https://user-images.githubusercontent.com/80649645/200962385-ea354f6b-304a-4658-998e-75e443d46405.png)

- player.js
![2022-11-10 (1)](https://user-images.githubusercontent.com/80649645/200962572-3d01707e-2797-4696-8cd3-fe145d00d834.png)

- bullet.js
![2022-11-10 (2)](https://user-images.githubusercontent.com/80649645/200963042-f9b32a4b-42bf-486c-8a50-b2874c3bade5.png)

- coins.js
![2022-11-10 (3)](https://user-images.githubusercontent.com/80649645/200963349-7665d59e-19de-4a1d-9070-2f0062a8fc56.png)

- enemy.js
![2022-11-10 (4)](https://user-images.githubusercontent.com/80649645/200963485-1128481d-7c8d-4448-9a43-dd107df15bc8.png)

- variables.js
![2022-11-10 (5)](https://user-images.githubusercontent.com/80649645/200963602-6c324274-7523-41b1-84ac-0ba6b1568ff6.png)

- menu.js
![2022-11-10 (6)](https://user-images.githubusercontent.com/80649645/200963836-05ca0225-7ee8-496e-aa2b-eb874ed46f92.png)


### Video of testing game
https://user-images.githubusercontent.com/80649645/201242847-d5628e50-c8a0-4988-9267-654e734dd144.mp4





*Music sources used in game
- Gfx Sounds https://gfxsounds.com/free-sound-effects
- Fesliyan Studios https://www.FesliyanStudios.com
- Mister Sound https://www.youtube.com/channel/UCD_MUh_-XkMVAh__EwG1_SA