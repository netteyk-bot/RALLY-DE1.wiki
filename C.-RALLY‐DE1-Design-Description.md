# **VGA and Visual Output**
The team outputs the game to the monitor via VGA using code provided by Dr. Jamieson (Jamieson, P. vga_driver HDL [HDL]. https://miamioh.instructure.com/courses/237581/files/folder/PROJECT). The code provided sets the pixel limits, width and height of the display. This is done using `HA_END` and `VA_END`, which defines the horizontal limit for active pixels (called "active" video in Figure 1), as well as `HS_STA` and `VS_STA`, which define the sync times (H sync and V sync in Figure 1) and start after the corresponding front porches. `HS_END` and `VS_END` define the end of the sync, and the `WIDTH` and `HEIGHT` define the horizontal and vertical pixel count, which is 799 for horizontal and 524 for vertical.

<img width="598" height="526" alt="image" src="https://github.com/user-attachments/assets/d151f4fd-5d6c-40cb-bea7-f334499c53e2" />

**Figure 1**

Once the horizontal and vertical timings have been created, as seen in Figure 2, the program sets the hsync and vsync using the `HS_STA`, `HS_END`, `VS_STA` and `VS_END`, which can be seen in Figure 3. The `VGA_BLANK_N` and `VGA_SYNC_N` signals are also set in Figure 3, and are control signals for the VGA. The `BLANK` signal ignores the RGB signals from the VGA if it is low.

<img width="486" height="148" alt="image" src="https://github.com/user-attachments/assets/1531cfc3-75b9-4f26-aaa4-3afcbb5906eb" />

**Figure 2**

<img width="389" height="112" alt="image" src="https://github.com/user-attachments/assets/2a5a22b1-3bd9-4f3d-b096-8d067a736916" />

**Figure 3**

The sequential block of the program creates a VGA clock by dividing the 50 MHz FPGA clock in half to get a 25 MHz clock, close enough to the VGA's 25.1 MHz clock to work with minimal issues. The program continues by drawing the x and y pixels if and only if the current pixel is within the `WIDTH` and `HEIGHT` values. Both of these can be seen in Figure 4:

<img width="377" height="413" alt="image" src="https://github.com/user-attachments/assets/b0837b0d-8c59-4521-8d83-4cc317f93195" />

**Figure 4**

# **Game States and Level Selection**
The team's version of the Rally-X game has four game states: idle, playing, win and lose. The idle state is the start screen of the game, where the player proceeds to pick the level that they wish to play using the DE1-SoC switches. Once a switch has been flipped, the screen transitions to the level that the player selected.

These states are controlled by a finite state machine, with one sequential block controlling the state change with the clock, and one combinational block controlling state changes with various if statements.

## Idle State
In the Idle state, the program sets a reg called `game_active` to zero. The program also checks if a level has been selected using the level_sw switches, and then sets the state to Play if it has. It also selects a level id based on the switch.

<img width="194" height="158" alt="image" src="https://github.com/user-attachments/assets/93375951-beb7-45d0-a7d4-fd8b04a6ecfa" />


## Play State
In the Play state, the program sets the value of `game_active` to one, indicating that the player is currently on a level. This reg will be used in other parts of the program. The level id is set here based on what switch is flipped, and if none of the switches are flipped, level_sw has a value of zero, and the program reverts to the Idle state. There are two other inputs in the program, `all_flags` and `time_out`, which are assigned a value of one (outside of the finite state machine) when the player collects all the flags or runs out of time, respectively. If `all_flags` has a value of one, the program transitions to the Win state, and if `time_out` has a value of one, then the program transitions to the Lose state.

<img width="178" height="245" alt="image" src="https://github.com/user-attachments/assets/7d93e458-34a2-4a56-b818-16cb2aad969e" />

## Win State
In the Win state, `game_active` is set to zero and it remains in the win state until the level switches are all set to zero. Once this is done, the game transitions back to the Idle state.

<img width="163" height="88" alt="image" src="https://github.com/user-attachments/assets/9ce8a619-61b0-4acb-85dd-3b4f9f186231" />

## Lose State
In the Lose state, `game_active` is set to zero and it remains in the lose state until the level switches are all set to zero. Once this is done, the game transitions back to the Idle state.

<img width="162" height="92" alt="image" src="https://github.com/user-attachments/assets/67484283-2cd7-4259-8aaa-a4bf232a744a" />

## Default State
The default state sets `game_active` to zero and transitions to the Idle state.

# **Map**
The map was created by dividing the screen into a grid. In the horizontal direction, the grid is divided into 20 blocks of 32 pixels each, and in the vertical direction, it is divided into 15 blocks of 32 pixels each. This was accomplished by creating two wires, gx and gy, and assigning them the first five bits of the x and y value of the pixel position, essentially dividing the number by 32. This creates the grid as described. 

<img width="455" height="47" alt="image" src="https://github.com/user-attachments/assets/95685a27-19ed-4654-ab5d-fda381d310dc" />

Each grid position can either be a wall, a flag or a road.

## Walls and Hard-Coded Levels 
In the case of walls, the game checks the player's current x pixel and y pixel, as well as the x pixel + player length and y pixel + player length, and then checks the player's "requested direction", which is obtained when the player pushes one of the movement buttons. If there is a wall in the player's requested direction, then the player is unable to move in that direction.

<img width="574" height="92" alt="image" src="https://github.com/user-attachments/assets/329d9c38-567b-4c3a-838f-a71353a43834" />

<img width="310" height="205" alt="image" src="https://github.com/user-attachments/assets/80700e25-347f-4569-9627-bf7e2811e773" />

The code snippet also shows examples of the levels that the teams designed using the grid system. The first level is a simple one with a wall down the middle and an "exit" at the top and bottom of it, seen below:

![IMG_2971](https://github.com/user-attachments/assets/7aa73d73-5f4b-4461-aebe-41c63a094a84)

The second level is a slightly more complex one, and resembles a simple maze. It can be seen below:

![IMG_2972](https://github.com/user-attachments/assets/d85406c9-c001-4897-bc9a-49c1925d231f)

The team added a significantly more complex map, which can be seen below:

![IMG_2973](https://github.com/user-attachments/assets/2bdc95a8-a1e7-44e5-a51b-e8723fbe449a)

In the case of flags, the game checks if the player's grid position overlaps with the flag position, which are hard-coded into the program. If they do overlap, then the player collects the flag, the game sends a 1 bit signal to a position in a bitmap that corresponds to that flag's position, and the flag stops getting drawn. Once all the flags have been collected, the bitmap will correspond to a matching bitmap in an if-statement, and an `all_flags` signal gets sent indicating that the level is complete.

# **Movement**
The player moves using the DE1-SoC keys. KEY[3] moves the player Up, KEY[2] moves the player Down, KEY[1] moves the player Left and KEY[0] moves the player Right. When one of the keys is pressed, the player keeps moving in the selected direction until they reach a wall or until they press another key to change direction. In the first case, the player stops moving when they collide with the wall. In the second case, the player starts moving in the selected direction when they reach the next grid location, assuming the move is not blocked by a wall.

# **Timer/Fuel**
The program has a timer which is represented by a fuel gauge and lasts approximately 24 seconds. The fuel gauge starts at full and is represented by a block of 96 pixels. For every 0.25 seconds, the block decreases in length by one pixel until it reaches zero, at which point `time_out` is turned to one and the game goes into the Lose state.