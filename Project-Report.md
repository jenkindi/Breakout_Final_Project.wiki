# Breakout Project Report
## High Level Description
In this project we created a game similar to Breakout by Atari. The goal of Breakout by Atari is to destroy all the bricks that are at the top of the screen using a paddle to bounce a ball to hit them all of them. For this project we programed a DE1-Soc board using the Verilog hardware description langued through Quartus software.
## Background Information
The direction of the ball is determined by where it hits on the paddle. The closer the ball is to the edge of the paddle, the sharper the angle at which the ball is reflected. When the ball is reflected off of a block or a wall the ball is reflected at the same angle that it hit the object at.

## Design Description
The basic idea of our version of Atari Breakout, and all of its different variations, is a game that moves sequentially through three states, Start -> Play -> Win/Lose.  The initial Start state sets up the display, showing the ball, paddle, and all of the blocks.  Then once the game starts, you enter the Play state where the ball starts moving and you use the paddle to deflect the ball and hit all of the blocks on the screen.  After each hit, the block that was hit disappears and the game ends once all the blocks have been hit, Win state, or the ball makes it mast the paddle and the player enters the Lose state.

### Breakdown on key parts of the game
When starting the design process it was important to start listing out all of the different aspects that would be required for the user interface: blocks, ball, paddle, boundaries, and collisions. 
* Block:  Each block requires an initial x and y coordinate that corresponds to the top left of the display, as well as an x-size and y-size.  These blocks would also require a variable to define if the block is alive or not, based on if the ball had collided with it previously.
* Ball: The ball requires an initial x and y coordinate as well as an x-size and y-size. This ball would also need to be constantly defined by some sort of vector that determined the direction in which the ball would be traveling.
* Paddle: The paddle also requires an initial x and y coordinate as well as an x-size and y-size.  There would also need to be two inputs that controlled which directions the paddle moved in the x direction.  This paddle also would be needed to trigger collisions with the ball.
* Boundaries: The boundaries need to restrict the movement of the ball and paddle, so that everything remains on the screen.  The boundaries would need to trigger collisions whenever the ball or paddle contacted it.
* Collisions:  Whenever the ball collides with the boundaries, paddle, or blocks we needed to flip either the x component or y component of the ball’s movement vector so that the ball can bounce.

We went from generating as many elements as possible that needed to be included on a white board,

![IMG_8594](https://github.com/user-attachments/assets/90d28caa-c648-4e06-9ac1-6c8941982594)

To a finished user interface that incorporates all the key components we identified

![IMG_8674](https://github.com/user-attachments/assets/a9544ef5-abae-46bf-9f88-54524c965240)

### Module Breakdown
#### Top Level Module (vga_driver_memory.v)

* This is the overall module of the project and includes the overall Finite State Machine that moves sequentially through three states: Start -> Play -> Win/Lose.  It stays in the start state until the start button is pressed, where it then enters the play state as the ball starts moving around the screen.  Once, the ball hits all of the blocks the game enters the win state, and if the ball falls below the paddle before it instead enters the lose state.  The win, lose, and play states can be viewed by clicking the links at the bottom of this report.
* This module also includes the main inputs to the game which are a start button, reset button, and two buttons meant for controlling the left and right movements of the paddle.  All of these inputs are controlled by keys on the DE1-SoC FPGA board.
* It further instantiates all of the other modules. These include the block collision, paddle movement and collision, boundary collision, ball movement, game clock, display, and vga driver modules.
* The final aspects of this module include the starting x and y positions of all 24 blocks, as well as all of the wires that interlock variables between the module instantiations.

#### Block Module (block_collision.v)

* This module’s purpose is to identify when the ball collides with the boundaries of any of the blocks.
* It incorporates a Finite State Machine that just goes from the Start state to the Go state once the game starts.  In the Go state, this module checks every tick of the game clock to see if ball’s x and y coordinates ever reach any of the boundaries on a given block.
* If the ball’s coordinates are somewhere along the top or bottom of the block, the block’s `blockTB_col` and `hit` variables turn to one for the given clock cycle.
* If the ball’s coordinates are somewhere along the left or right of the block, the block’s `blockLR_col` and `hit` variables turn to one for the given clock cycle.
* After the first time either a TB or LR collision occurs, the block’s `hit` variable is permanently set to one and its `blockTB_col` and `blockLR_col` are set to zero.  This way, once a block gets hit, the block will disappear because `hit` is 1 and then it will no longer register any collisions.

#### Paddle Movement Module (paddle_move.v)

* This module controls the paddle’s left and right movements
* It incorporates a Finite State Machine that begins in the Start state and then operates within the Stay, Move_L, and Move_R states once the game begins.
* If the left movement key is pressed the paddle will move left, if the right movement key is pressed the paddle will move right, and if both keys or no keys are pressed the paddle will remain still.
* It is also important to note that the paddle will stop moving once it reaches either of the left and right boundaries and just remain still.

#### Paddle Collision Module (paddle_collision.v)

* This module’s purpose is to identify when the ball collides with the paddle and then to assign the ball a new movement vector.
* It incorporates a Finite State Machine that just goes from the Start state to the Go state once the game starts.  In the Go state, this module checks every tick of the clock to see if the ball's x and y coordinates ever hit the top edge of the paddle.
* If the ball’s coordinates are somewhere along the top edge of the paddle, `paddle_col` will turn to one for a clock cycle in order to register this collision.
* Whenever the ball collides with the paddle, a `ball_angle` variable will also be assigned a new value using a look up table based on where the ball hits on the paddle. The paddle is a total of 160 pixels in width in the x direction, with each segment assigned a different ball movement vector. 
  * 0 to 20: Every game clock cycle the ball will move three pixels to the left and one pixel up.
  * 20 to 40: Every game clock cycle the ball will move two pixels to the left and one pixel up.
  * 40 to 70: Every game clock cycle the ball will move one pixel to the left and one pixel up.
  * 70 to 90: Every game clock cycle the ball will move one pixel up.
  * 90 to 120: Every game clock cycle the ball will move one pixel to the right and one pixel up.
  * 120 to 140: Every game clock cycle the ball will move two pixels to the right and one pixel up.
  * 140 to 160: Every game clock cycle the ball will move three pixels to the right and one pixel up.
* After every collision the `paddle_col` will go back to zero, but the `ball_angle` variable will remain the same until the ball hits the paddle again.
All of the possible paths the ball can take after hitting the paddle:

![IMG_8686](https://github.com/user-attachments/assets/07086369-b470-4ceb-8f37-05bbd09d9459)

#### Boundary Collision Module (boundary_collision.v)

* This module’s purpose is to identify when the ball collides with either the walls or ceiling.
* It incorporates a Finite State Machine that just goes from the Start state to the Go state once the game starts.  In the Go state, this module checks every tick of the clock to see if ball’s x and y coordinates ever reach any of the walls or ceiling.
* If the ball’s coordinates are somewhere along the ceiling, the `ceiling_col` will turn to one for a clock cycle in order to register this collision.
* If the ball’s coordinates are somewhere along either wall, the `wall_col` will turn to one for a clock cycle in order to register this collision.
* After each collision both variables will go back to zero and await the next collision.

#### Ball Movement Module (ball_move.v)

* The ball movement module controls all of the ball's movements across the board which includes all of the changing directions when collisions occur.  
* This module incorporates a 7 stage finite state machine that operates and changes state every single tick of the game clock.  It operates between the Start, Start_Ball_Move, Ball_Move, Switch_X, Switch_Y, Paddle, and Done states.
  * Start: Active until the user starts the game
  * Start_Ball_Move: Initializes ball movement straight down once game starts
  * Ball_move:  Ball moves in the vector corresponding to the current movement vector defined as `ball_angle`.  The `vert_vector` variable is also used to set if the ball is moving up or down.  Stays in this state until a collision occurs.
  * Switch_X: This state occurs when the ball collides with either wall or any of the left right boundaries of the current existing blocks.  The x component of the vector is flipped to its opposite, so the ball moves in the opposite x direction but with the same magnitude.
  * Switch_Y: This state occurs when the ball collides with the ceiling or any of the top bottom boundaries of the current existing blocks. The y component of the vector is flipped to its opposite, so the ball movies in the opposite y direction but with the same magnitude
  * Paddle:  When the ball collides with the paddle, a new movement vector is defined and the `vert_vector` of the ball switches so the ball is now going up.
  * Done: If the ball ever goes below the paddle, the module remains in this state and the loss variable is switched to one and the game is over.

#### Game Clock Module (new_clock.v)

* The purpose of this module is to create a slower clock for the game opposed to the standard 50Mhz clock.  A slower clock allows for the ball and paddle to move at a reasonable speed that can be seen by the user.
* This clock is created by essentially just counting 300,000 50MHz clock ticks and then turning the game clock to one, and then back off again and resetting the counter. The 300,000 number comes from testing out different speeds and finding something that looked reasonable on display.

#### Display Module (display.v)

* This module is used to determine what color every pixel on the screen should be at all times.  The top module loops all of the pixels on the screen though this instantiation, where the output color is displayed for each pixel.
* The Finite State Machine for this module operates between the XY state as well as states for four different colors: Red, White, Black, and Green.  
* The XY operates through a bunch of if statements that determine what color that pixel should be.  The blocks alternate between red and white colors, so pixels falling within each block are assigned their corresponding color.  But, if the `hit` variable for that block is one, then there will be no block displayed.  The paddle and ball will make the pixels within their boundaries white, and every other pixel on the screen will be black.  
* The screen will turn Green when all the blocks have been hit, and will turn red if the game has been lost.
* For each pixel, the output is a 24 bit color code that corresponds to the correct color that goes into the vga driver in the main module.




## Results
When working through generating the design for our project we made sure to work step by step and focus on generating, implementing, and debugging one module at a time.  This way the project had some sort of result at all times, and was just improved with every new module. Our step by step process is as follow:
* We first spent time understanding Dr. Jamieson's vga driver and how to use it.  We practiced by making different shapes on the screen and testing out different color codes.
* Generated the display module so that all the blocks could be seen, as well as a stationary ball and paddle.
* Created the game clock so that the paddle and ball could move accurately in the future.
* Created the paddle move module, so the paddle would be receptive to the keys and would move as we pressed them. 
* Implemented the ball move and paddle collision modules at the same time so the ball would start moving down, and would take the movement vector corresponding to where it collided with the paddle.
* Added the boundary collision, so the ball would bounce throughout the screen.
* The block module was the final piece that we implemented and completed the game
### Final Result:  
Our finished game successfully operates our own personal take on Atari Breakout.  The ball correctly takes on a new angle based on where it hits the paddle, and all of its collisions with the boundaries and blocks operate as they should.  Each block disappears when hit, so that it no longer can create collisions, and the overall game logic works correctly displaying what happens when you win and lose.  The demonstration of our game can be seen in the YouTube link below, where we demonstrate what happens when all of the blocks are hit, and also if the ball falls below the paddle.


## Conclusion
In this project, we used our knowledge of digital system design and Verilog to build a complete hardware version of Atari Breakout using FPGA logic and VGA output. Developing this project required coordinating multiple independent modules, handling timing, implementing collision detection, and designing finite state machines that controlled the game’s flow. The final result is a fully functional and visually interactive design, as seen in the video demonstrations

## Citations

VGA driver was acquired through [Dr. Jamieson](https://www.drpeterjamieson.com/teaching.html). Folder name: [vga_driver](https://github.com/jenkindi/Breakout_Final_Project/tree/main/vga_driver)
* Used in [vga_driver_memory.v lines 123-139](https://github.com/jenkindi/Breakout_Final_Project/blob/main/vga_driver_memory.v)

## Video Demonstration

* [Basic Gameplay](https://youtube.com/shorts/huwnWrDuKDE)
* [Win Example](https://youtube.com/shorts/wK5194AA0f8)
* [Lose Example](https://youtube.com/shorts/XZ2VNXdS1Fs)