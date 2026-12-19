# 3d-room-mario-Maga

![Screen](https://github.com/AndyMagwayer/3d-room-mario-Maga/blob/main/Screenshot%202023-09-03%20165857.png)

## Deploy:
https://3d-room-mario-maga.netlify.app/

# About:

this project done with the basic structure of css and for doing it in 3d i used JavaScript

## Edit faces around their hinge

The room’s CSS faces rotate around an explicit `transform-origin`, often the top-left corner. When a panel opens a visible seam, compare the neighboring faces’ origins and translate distances in [main.css](main.css) before shifting the outer camera.
