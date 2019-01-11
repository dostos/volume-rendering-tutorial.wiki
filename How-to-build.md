# TODO List
### 1. Define a camera, rendering target (volume) and the image plane in a coordinates system
![CoordinateSystem](https://docs.godotengine.org/ko/latest/_images/raycast_projection.png)
### 2. Define a ray per pixel in the image plane
![RayCast](https://static.packt-cdn.com/products/9781849695046/graphics/5046_07_03.jpg)
### 3. For each ray
![raycast](https://upload.wikimedia.org/wikipedia/commons/thumb/7/76/Volume_ray_casting.svg/1920px-Volume_ray_casting.svg.png)
* Sample voxels along the ray
* Map data value to color and opacity
* Shading (Optional)
* Compositing
### 4. Pass the image buffer to **Editor**
`
UpdateTexture(pImage, width, height);
`
### 5. Camera movement using keyboard / mouse input
https://en.wikibooks.org/wiki/OpenGL_Programming/Modern_OpenGL_Tutorial_Arcball