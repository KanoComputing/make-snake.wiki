# Editor
The Editor is a tool to customise a theme.<br>
This theme can be found in your home directory: `~/.kanoprofile/apps/make-snake/data/custom_theme`

![](http://i.imgur.com/8SxvN9V.png)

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

![Screenshot](http://i.imgur.com/RQrPGP0.png)

### Minimal

![Minimal theme screenshot](http://i.imgur.com/Vifr60Q.png)

### Jungle

![Jungle theme screenshot](http://i.imgur.com/EowBXqS.png)

### 80s

![80s theme screenshot](http://i.imgur.com/m1L6ucv.png)