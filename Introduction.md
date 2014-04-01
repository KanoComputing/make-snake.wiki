# The game
Make-Snake is a fun introduction to the Linux shell, with a command line game that lets you change sizes and themes. It’s a great teaching tool for beginners, easy to contribute to, and a fun activity for anyone who wants to create their own version of the [classic game](http://en.wikipedia.org/wiki/Snake_%28video_game%29).

# How to install it 
### Kano OS
Make-Snake is installed by default in Kano OS.<br>
Package name: make-snake<br>
Executable path: /usr/bin/make-snake<br>
Sources: /usr/share/make-snake<br>

### Other environments
Make sure you meet the following dependencies:<br>
```sudo apt-get install python-webkit```

1. ```git clone git@github.com:KanoComputing/Snake.git```
2. ```cd Snake```
3. ```python snake```

Dependencies: kanoapplib and kano-profile


# Options 
```
Usage: snake [options]

Options:
  -h, --help            show this help message and exit
  -b BOARD, --board=BOARD
                        Board size (s | m | l)
  -s SPEED, --speed=SPEED
                        Game speed (s | m | f)
  -t THEME, --theme=THEME
                        Game theme (classic | minimal | jungle | 80s | custom)
  -m, --ModeTutorial    Closes game after game over
  -e, --editor          Enter editor mode
```
# Controls
* Keyboard arrows > Move
* Q > quit

# Tutorial
The aim of this project is to teach the use of a basic command with different arguments. The executable can be found under `/bin/make-snake`.<br>
List of challenges:

1. `python snake` > launch the game 
2. `python snake -b m` > change the board size through a parameter 
3. `python snake -s f` > change the speed through a parameter
4. `python snake -t jungle` > Select a theme
5. `python snake -e` > Enter on Editor mode
6. `python snake -t custom` > Load a the theme created
7. `python snake --help` > Learn about the help parameter
8. Playground > free mode

