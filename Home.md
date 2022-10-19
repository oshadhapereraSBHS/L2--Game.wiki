## Game overview
- player will have to jump or use bullets to stop enemies from hitting it. 

## Winning and losing
- player has 3 lives. 1 life is lost each time enemy is touched. can replay to improve score.

## User control
- upkey for player to jump. directional keys will not be used because the player will be constantly moving forward and cannot move horizontally or vertically except for jumping. 
- space bar for shooting.

## Sprite behaviour

## Feedback

## What was done in response

## Code planning
### variables
### constants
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







Relevant implication