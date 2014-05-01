### Dev environment: Kano DevBox
1. Make sure you install [Kano DevBox](https://github.com/KanoComputing/kano-debber/wiki/Kano-DevBox) and you start it
2. Install *make-snake* using the icon on the desktop
![desktop](http://dev.kano.me/public/devbox-screenshot.png)
3. Now you will be able to run and develop make-snake on Kano DevBox! 
4. Open a terminal and type `make-snake`.<br>If you want to run the game directly then type `python /usr/share/make-snake`. (Make sure the window is big enough, otherwise snake might not run properly)

### Project details

The project is written in Python2.7 with the [curses library](http://en.wikipedia.org/wiki/Curses_%28programming_library%29), expect for the tutorial (/bin/make-snake) with is a bash script. 

snake/<br>
...*\_\_main\_\_.py* > Entry point. Initialises all the different components.<br>
...*config.py* > Declaration of constants: game speed and sizes, points etc.<br>
...*console.py* > Contains a function to determine the console size.<br>
...*controls.py* > Manages the user input.<br>
...*custom_theme* > This file will be loaded by the game and modified by the editor.<br>
...*game.py* > Game controller: movement, collision detection, apples cycle.<br>
...*gameloop.py* > Contains the infinite loop: update + rendering.<br>
...*gamestate.py* > save/load the state (game statistics and level).<br>
...*graphics.py* > All that has to do with the rendering.<br>
...*parser.py* > Defines the different parameters.<br>
...*stage.py* > Initialises the game based on the parameters passed as input.<br>
...*theme.py* > Load the appropriate theme.<br>
...*themes.py* > Defines the different themes.<br>

snake-editor/<br>
...*\_\_main\_\_.py* > Entry point. Initialises all the different components, needed to run the Editor on stand-alone.<br>
...*console.py* > Contains a function to determine the console size. Duplicated code<br>
...*controls.py* > Manages the user input.<br>
...*game.py* > Positions the snake and apples.<br>
...*gameloop.py* > Contains the infinite loop: update + rendering.<br>
...*gamestate.py* > save/load the state (game statistics and level).<br>
...*graphics.py* > All that has to do with the rendering.<br>
...*menus.py* > Defines the different menus.<br>
...*stage.py* > Sets the board size.<br>
...*theme.py* > Load the custom theme.<br>
   