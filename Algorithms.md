Each player has a position and a target and moves in a straight line in the direction of its target every frame.

Each client updates positions for all players (on their screen) every frame. The Client sends a new player target to the server every time the player clicks somewhere on the screen.

When the server gets a new player target, it broadcasts it to all clients.

Once this algorithm is working, I'll update it to make the server move players as well and send position updates once or several times a second.
