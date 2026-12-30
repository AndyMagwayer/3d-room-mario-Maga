# 3d-room-mario-Maga

![Screen](https://github.com/AndyMagwayer/3d-room-mario-Maga/blob/main/Screenshot%202023-09-03%20165857.png)

## Deploy:
https://3d-room-mario-maga.netlify.app/

# About:

this project done with the basic structure of css and for doing it in 3d i used JavaScript

## Keep the numbered light layers in DOM order

The `.h-light:nth-of-type(...)` rules in [main.css](main.css) assign different glow sizes, positions and filters by sibling index. Reordering or inserting a `.h-light` element in [index.html](index.html) changes which numbered style it receives. When refactoring the scene markup, preserve the original light order or replace the positional selectors with explicit class names; compare the scene at the same camera angle afterward.
