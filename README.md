# 3d-room-mario-Maga

![Screen](https://github.com/AndyMagwayer/3d-room-mario-Maga/blob/main/Screenshot%202023-09-03%20165857.png)

## Deploy:
https://3d-room-mario-maga.netlify.app/

# About:

this project done with the basic structure of css and for doing it in 3d i used JavaScript

## Scope the scene's reset to its own container

[main.css](main.css) sets `transform-style: preserve-3d`, `user-select: none` and transparent tap highlighting on `*`, `*::after` and `*::before`. As a standalone page this reaches the room's layered faces, but importing the stylesheet into a portfolio also affects unrelated text and controls. In an embedded version, scope the reset to the room component and its pseudo-elements; check that headings and surrounding text remain selectable outside the scene.
