# 3D computer simulation of celestial bodies and dark matter.

# Programming language
This simulation was written in Java and OpenGL as an API.

![img 18](https://github.com/David654/DarkMatterSimulation/assets/46841392/675d800a-b698-4603-8d9e-2fb9f9b1a86b)

# Physics
The basis of the entire simulation is the Newton's law of universal gravitation and Newton's second law. Calculation of objects' positions and velocities is performed using Leapfrog integration.

$F=G\frac{M_{1}M_{2}}{r^{2}}=ma$

![img 31](https://github.com/David654/DarkMatterSimulation/assets/46841392/de1ce2a4-57d3-4a97-ac71-8298fa218f24)

# 3D Graphics
3D graphics was created with the help of Ray marching algorithm and SDFs (Signed distance functions).

Ray marching is a fairly new technique used to render scenes in real time.

Objects in the scene are defined by an analytical equation, which is a signed distance function (SDF for short) and describes the shortest distance between a point and the surface of all objects in the scene.

![img 19](https://github.com/David654/DarkMatterSimulation/assets/46841392/d443f2fe-f564-4fbf-85ce-70f46c7deb3c)

# Visualization of dark matter
Dark matter is visualized in the form of volumetric clouds surrounding each object, which are created using the ray marching algorithm.
The simulation has the ability to adjust the energy density of dark matter, which will affect the behavior of the object it surrounds.
It was decided to distinguish the energy density of dark matter by the density of clouds and their color: red is the highest density, green is the lowest.

![img 39](https://github.com/David654/DarkMatterSimulation/assets/46841392/163dbb80-3ada-4196-ae18-c3d85446ce82)

