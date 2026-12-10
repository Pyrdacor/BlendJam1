# Robinia Wood

Robinia Wood is a small 2D platformer written for the Blend Jam 1
in a week from scratch without AI.

Blend Jam 1 has the theme "Botany x Heist".

*The plant people have no water anymore as strange thirsty 'things' appear everywhere.
Robinia Wood, a plant warrior, is on a mission to steal water from those 'things' to give it to the poor plants.*

**[Play it in the browser](https://pyrdacor.github.io/BlendJam1/)**

Download for **[Windows](https://github.com/Pyrdacor/BlendJam1/releases/download/v1.0/RobiniaWood-1.0-windows.zip)** or **[Linux](https://github.com/Pyrdacor/BlendJam1/releases/download/v1.0/RobiniaWood-1.0-linux.tar.gz)**

## Building for each system

| System | Command | Result |
|---|---|---|
| Windows | `cshiftc build` (on Windows) | `bin/RobiniaWood.exe` |
| Linux | `cshiftc build` (on Linux; the window needs X11 at run time, as every desktop has) | `bin/RobiniaWood` |
| Browser | `cshiftc publish` (on any system) | `bin/RobiniaWood.html`: one file with everything, it opens with a double click |

`cshiftc serve --open` shows the page in the browser and builds it again whenever a file changes.


## Disclaimer

The project template was generated with `cshiftc new game2d`. It creates the files:
- main.cshift
- Sound.cshift
- cshift.json
- build.yml

I extended the project based on that.

No AI was used for anything. Graphics were created by hand in Paint.net, code was written by hand in VSCode.

Sounds are from pixabay.com.

Maps were created in Paint.net (layout) + Notepad (map objects).
