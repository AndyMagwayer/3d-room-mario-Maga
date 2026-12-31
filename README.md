# 3d-room-mario-Maga

![Screen](https://github.com/AndyMagwayer/3d-room-mario-Maga/blob/main/Screenshot%202023-09-03%20165857.png)

## Deploy:
https://3d-room-mario-maga.netlify.app/

# About:

this project done with the basic structure of css and for doing it in 3d i used JavaScript

## Separate ambient screen flicker from pointer-driven perspective

[main.css](main.css) animates `.tablet__top` with `pantalla-tablet` every 0.25 seconds; it also defines `pantalla-tv` and `luz-tv` keyframes. These CSS effects are independent of the room transform written by [script.js](script.js). For a motion-sensitive version, turn off screen flicker while retaining a stable illuminated frame, then separately decide whether to permit pointer-driven room movement.
