The project is written in Python2.7 with the [curses library](http://en.wikipedia.org/wiki/Curses_%28programming_library%29), expect for the tutorial (/bin/make-snake) with is a bash script. 

snake/
   __main__.py > Entry point. Initialises all the different components.
   config.py > Declaration of constants: game speed and sizes, points etc.
   console.py > Contains a function to determine the console size.
   controls.py > Manages the user input.
   custom_theme > This file will be loaded by the game and modified by the editor.
   game.py > Game controller: movement, collision detection, apples cycle
   gameloop.py > Contains the infinite loop: update + rendering
   gamestate.py > save/load the state (game statistics and level)
   graphics.py > All that has to do with the rendering 
   parser.py > Defines the different parameters
   stage.py > Initialises the game based on the parameters passed as input
   theme.py > Load the appropriate theme 
   themes.py > Defines the different themes
   