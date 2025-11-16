_wip_

Character automatically moves to the right.
Character approaches an obstacle.
User interacts with an obstacle and the character overcomes the obstacle.
Interacting will require increasingly more difficult input.
Apart from interact mechanics there are also falling down mechanics

_The game will be designed for mobile phones and the computer. When later mentioned, when I am referring to clicking or pressing a button that will be an equivalent of tapping on the hand-held screen._


# 1. Increasing character movement speed

The character will likely be a 2 year old girl, which just learned how to walk. It is intended for the User to experience falling down a lot. After the fall, there are different events presented that introduce characters and the narrative. Think of roguelike runner, where you reset your movement like it was your progress, but every time you do so, you are given a piece of information about the character and its environment.

## 1.1. Types of movement speed
- sightsee - child walks slowly and often stops to ponder about the environment around her
- walk - child starts walking with intent towards the right hand side of the screen
- stride - child takes longer strides, with chin to her chest, eyes focused on the horizon
- penguin - child raises her shoulders, tense up and attempts to run with small penguin like steps, arms stretched out to the sides
- danger - child runs and looks like its about to fall, she does not swing her arms, has it more in front of her slightly

## 1.2. Game pace increase mechanic
- from standstill character's movement is set to sightsee. The slowest movement.
- when the character overcomes the first obstacle it will continue at the exact same pace towards another obstacle
- after three obstacles, the character will start walking.
- when the character approaches an obstacle and the User does nothing, the child will stop until there is an input from the User
- if the User uses input, the character overcomes an obstacle and continues forward
- then, a timed-click is introduced and if the user will successfully overcome three obstacles in a timed fashion, the character will increase movement to stride
- if the User does nothing when the character strides into the obstacle, the character will stop and reset to sightsee starting movement progression from the beggining
- if the User uses the correct input the character will continue striding, until the 3rd obstacle when the movement will be changed to penguin
- if the User fail to time or use the correct input when the character is in 'penguin' run - the character will FALL resetting the movement progression
- if the User successfully overcomes three obstacles while the character is running, the movement will increase to 'danger'. 
- if the User fail to time or use the correct input when the character is in 'danger' run - the character will FALL resetting the movement progression
- movement does not change after overcoming obstacles in 'danger' run anymore

# 2. Dealing with obstacles

## 2.1. one click/tap mechanic
- when the character stops in front of the obstacle, clicking anywhere on the screen
will make the character overcome an obstacle in a regular way and continue movement

## 2.2. timed click/tap mechanic
- when the character approaches an obstacle, clicking anywhere on the screen exactly when the character is 20-40 units from the obstacle will make the character overcome an obstacle in a special way and continue the movement

## 2.3. click/tap and hold mechanic
- when the character stops in front of the obstacle, clicking and holding anywhere on the screen will make the character overcome an obstacle

## 2.4. timed click/tap and hold mechanic
- when the character approaches an obstacle, clicking and holding anywhere on the screen exactly when the character is 40-60 units from the obstacle will make the character overcome an obstacle in a special way and continue the movement

## 2.5. point and click/tap mechanic
- when the character approaches an obstacle clicking at the exact pre-set spot on the screen will make the character overcome an obstacle

## 2.6. point and click/tap and hold mechanic
- when the character approaches an obstacle clicking and holding at the exact pre-set spot on the screen will make the character overcome an obstacle

## 2.7. click/tap and hold and swipe mechanic
- when the character approaches an obstacle clicking and holding and swiping through the obstacle will make the character overcome an obstacle

# 3. Failing to overcome an obstacle

## 3.1. Stopping movement
- Up until the stride movement speed, the User will stop moving when bumping into an obstacle. This does not make a the child to fall down, rather slowly overcome an obstacle.

## 3.2. Falling down
- When the User fails to use correct input during penguin or danger run, the character will fall and trigger random event from the **list of 10 events**(WIP) that introduce a little narrative.