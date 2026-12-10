# Robinia Wood

tbd (see Concept.md for now)

## Building for each system

| System | Command | Result |
|---|---|---|
| Windows | `cshiftc build` (on Windows) | `bin/RobiniaWood.exe` |
| Linux | `cshiftc build` (on Linux; the window needs X11 at run time, as every desktop has) | `bin/RobiniaWood` |
| Browser | `cshiftc publish` (on any system) | `bin/RobiniaWood.html`: one file with everything, it opens with a double click |

`cshiftc serve --open` shows the page in the browser and builds it again whenever a file changes.

The workflow `.github/workflows/build.yml` builds all three on GitHub with each push; the results are the artifacts
of the run.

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
