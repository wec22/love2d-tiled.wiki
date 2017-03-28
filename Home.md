Welcome to the love2d-tiled wiki!
This is a custom implementation of the tiled map format, designed for my game, [gigageon](http://github.com/wec22/gigageon).  It was designed to use as much of the features of tiled as possible.  It supports, opacity, group layers, image layers, and future support for tile animation.

## use
1. export your Tiled maps using the lua export
2. require the library
    
    ```lua local tiled = require("lib.tiled")```
3. create a new map and pass in the path to the exported lua file excluding file extension

    ```lua testMap = tiled.map("path/to/file")```
4. draw the map

    ```lua testMap:draw() ```