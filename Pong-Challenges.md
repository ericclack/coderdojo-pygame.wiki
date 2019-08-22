## Starter challenges:

1. The game is too easy because you can move the bat up and down. Fix this so that it only moves left and right. 

2. Add some sounds to the game when you hit the ball with the bat, and when a brick is knocked out of the wall. How to: 
 * https://pygame-zero.readthedocs.io/en/stable/builtins.html#sounds
 * Get free sounds at https://freesound.org

## Intermediate challenges:

3. There's no way to lose a life or lose the game. Make the game end if you miss the ball. 

4. There's no way to complete a level. Let the user win by destroying all of the bricks. 

For these challenges you might want to display a message on the screen, here's how: put code like this into your `draw` function: 

```
screen.draw.text("Hello", (100, 100))
```

## Hard challenges:

5. Add levels and lives. Think about what happens in the next level, how's the game harder or different in each level?

6. The way the ball bounces on the bat makes it impossible to direct the ball. Change it so that the ball's angle of bounce is determined by where you hit it -- e.g. in the middle it straight up the screen. 
