# Editor
The Editor is a tool to customise a theme.<br>
This theme can be found in your home directory: `~/Snake-content/custom_theme` [TODO: lying]

[TODO: screenshot of the editor]

# Themes

A theme is composed by the colours and "pair of characters" for the different components (background, snake, apple, border and lives). Here is an example:

```
    'minimal': {
        "colors": {
            "default": (curses.COLOR_WHITE, curses.COLOR_BLACK),
            "bg": (curses.COLOR_BLACK, curses.COLOR_BLACK),
            "snake": (curses.COLOR_WHITE, curses.COLOR_BLACK),
            "apple": (curses.COLOR_WHITE, curses.COLOR_BLACK),
            "border": (curses.COLOR_WHITE, curses.COLOR_BLACK),
            "lives": (curses.COLOR_WHITE, curses.COLOR_BLACK),
        },
        "tiles": {
            "snake-body": '[]',
            "apple": '()',
            "border-h": '-',
            "border-v": ' |',
            "border-c": ' +',
            "lives": '{}'
        }
    },
```
The default themes can be found in `/snake/themes.py`

### Available curses colours
```
COLOR_BLACK
COLOR_RED
COLOR_GREEN
COLOR_YELLOW
COLOR_BLUE
COLOR_MAGENTA
COLOR_CYAN
COLOR_WHITE
```

### Classic

![Screenshot](http://s2.postimg.org/tzpt8rs09/snake.png)

### Minimal

![Minimal theme screenshot](http://s15.postimg.org/9qnoxbauj/snake_minimal.png)

### Jungle

![Jungle theme screenshot](http://s9.postimg.org/f37kp89lr/snake_jungle.png)

### 80s

![80s theme screenshot](http://s23.postimg.org/k27e601uy/snake80s.jpg)