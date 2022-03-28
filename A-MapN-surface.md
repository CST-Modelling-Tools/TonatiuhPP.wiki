A common approach in computer graphics to add details for planar surfaces without using more polygons is performed by the so called normal mapping. Tonatiuh++ has now the capability of designing surfaces using normal mapping by selecting the MapN function from the drop down shapeRT menu as shown in Figure 1. The Figure below actually shows a pentagon surface creation using normal mapping. In the example, parabola normals have been interpolated on a rectangular grid, and as a result, the flat pentagon shape works as a parabolic mirror focusing the light in the parabola focal point.

![image](https://user-images.githubusercontent.com/37624824/160421677-8f82af81-71ce-4b6e-acf3-6f99a87b7b1a.png)

A Jupyter notebok is included in the examples folder in the installation directory of Tonatiuh++ that has been used to interpolate the parabola normals to the pentagon. A screenshot of the notebook is shown in Figure 2.

![image](https://user-images.githubusercontent.com/37624824/160421726-1156b30e-4abf-49c0-8f86-a8c9ab0a5b65.png)

Within Tonatiuh++, the normals are set in the parameters editor as shown in Figure 3. The parameters editor pop-up window comes up by pressing the normals parameter as shown in the Figure below. Below this, the other parameters related to the mapping are set, i.e. dims, xLimits, yLimits as shown below.

![image](https://user-images.githubusercontent.com/37624824/160421771-c098ce77-d6c2-4772-a158-c8e6d36679f1.png)

The above example is included in the examples folder of the Tonatiuh++ installation directory. A how to video in shown below on how to recreate the above surface. 
![MapN_function](https://user-images.githubusercontent.com/37624824/160421849-c6d2d7c9-449f-4f8a-bb0c-67d0101b625e.gif)

