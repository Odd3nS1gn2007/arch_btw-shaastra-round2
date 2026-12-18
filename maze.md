# misc/Maze_puzzle — Shaastra

**Category:** Misc  
**Points:** 68  
**Flag:** `Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}`

## Challenge Description

You wake up inside a dark labyrinth with no map and no binary—only a live terminal to the server. Navigate step by step using `w`, `s`, `a`, and `d`, and pay close attention to every response you get back.

Some directions are blocked by walls, others let you move forward and backtrack, and certain wrong turns will end your run on the spot. Find a safe route to the exit to claim the flag.

**Service:**
```bash
nc 34.100.195.217 5002

Solution
1. Understanding the Protocol
The service accepts individual movement commands:
Response	Meaning
Blocked by a wall.	The selected direction is blocked.
Moved. (exits: N)	Movement was successful.
You're trapped!	The move triggered a fatal trap and terminated the run.
The maze could be explored by sending movement commands and observing the server's responses.
2. Maze Exploration Using DFS
Manually exploring the maze would be inefficient, especially because certain movements could terminate the session.

I used an automated Python explorer (maze_explore.py) based on Depth-First Search (DFS).

The algorithm worked as follows:
1. Start from the initial position.
2. Probe all four possible directions (w, a, s, d).
3. Record successful movements and blocked directions.
4. Recursively explore newly discovered cells.
5. Backtrack using the inverse movement to explore other branches.
6. Maintain the discovered maze information throughout the exploration.
The maze was treated as persistent, allowing previously discovered information to be reused.
3. Handling Fatal Traps
A major challenge was that some directions triggered traps, immediately terminating the current connection.

To handle this, the explorer used a recovery mechanism:
1. Detect when a movement resulted in You're trapped!.
2. Reconnect to the service.
3. Replay the previously discovered safe movement sequence in one burst.
4. Mark the direction that caused the fatal move as a trap.
5. Continue DFS exploration from the recovered position.
This prevented the exploration process from losing all its progress whenever a trap was encountered.
4. Reaching the Exit
The automated explorer successfully mapped approximately 50 cells and encountered 6 traps during the process.

Eventually, it reached the exit cell at coordinates (12, 12). The server returned the flag directly upon reaching the exit.

An interesting observation was that the exits: N hint in the movement response was not required. Standard DFS exploration was sufficient to map the maze and find the exit.