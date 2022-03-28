For illustrating how to step-by-step set-up and run a ray-tracing simulation, a Cassegrain reflector simulation as shown in Figure 1 is discussed in this page. The Cassegrain reflector is a combination of a primary concave mirror and a secondary convex mirror, often used in optical telescopes and radio antennas, the main characteristic being that the optical path folds back onto itself, relative to the optical system's primary mirror entrance aperture. The reflector is composed of three components, a primary mirror, a secondary mirror and a receiver. 

![ray_tracing_close](https://user-images.githubusercontent.com/37624824/160395282-0f6fc4e1-d751-4fdf-b6dc-bf54f0a9f265.png)

For creating the simulation scene, press the Scene tab on the vertical panel at the right of the screen. A Node is defined as a brown button with a cartesian coordinate system sign inside. A Shape is defined as a gray button with a triangle inside. To add the primary mirror, press the Node and then on the node add a Shape as shown in Figure 2. Rename the Node as Primary by double-clicking on the name. Clicking on the Primary node will enable the user to set the parameters of the node in the bottom panel. Here the translation, rotation and scale of the scene (if any) within the terrain grid can be set. For this primary mirror, we are keeping its location in the center of the grid, so no parameters should be changed here and must be kept as shown in Figure 2. 

![primary_mirror](https://user-images.githubusercontent.com/37624824/160395470-22f47040-07dd-4a6c-9252-a901e09a205b.png)

By pressing on the shape icon the related parameters will come up in the bottom panel. Here the user can set-up the parameters related to the shape and optics of the primary mirror as shown in Figure 3.   

![primary_mirror_setup](https://user-images.githubusercontent.com/37624824/160395540-d5e996c6-4490-4ce7-9716-e5f8c537a695.png)

For the shapeRT parameter, press on the corresponding Value and a drop down menu will appear. From there choose Parabolic shape and for the focal length fx and fy set 8 as shown below.

![primary_mirror_setup_](https://user-images.githubusercontent.com/37624824/160395589-bc110ba2-665b-499a-9401-7e2239269495.png)

For the profileRT parameter chose Circular from the drop-down menu as shown below. For the rmin and rmax set 0.3 and 1 respectively.

![primary_mirror_setup_2](https://user-images.githubusercontent.com/37624824/160395621-59311713-ee94-4af7-a7bf-5ae4b55e4501.png)

For the materialRT parameter set it as specular from the drop-down menu and set the reflectivity to 0.9 with Gaussian distribution and 0 slope.   

![primary_mirror_setup_3](https://user-images.githubusercontent.com/37624824/160395719-ab0d2613-b25b-4bdd-9fa9-d780a929468e.png)

The primary mirror is set-up. For creating the secondary mirror, insert another Node and on the Node insert a new Shape as shown below. Now we need the secondary mirror to be translated by 6.68m above the primary mirror, thus set the translation to:  translation 0 0 6.68 as shown below. 

![secondary_mirror (1)](https://user-images.githubusercontent.com/37624824/160396738-5f306587-b917-4d9f-b234-331206313acd.png)

For the shape properties of the mirror, set a Hyperbolic shape with a Circular profile as shown below. Set also Specular for the material and set the reflectivity to 0.9 with Gaussian distribution and 0 slope as shown in Figure 8.

![secondary_mirror_2](https://user-images.githubusercontent.com/37624824/160396780-61c9a081-0622-47c3-b076-ed92b3e23660.png)

Finally, for the receiver, insert another Node and attach a new Shape on it. Translate the receiver 1m below the primary mirror by setting the translation to 0 0 -1 as shown below.

![image](https://user-images.githubusercontent.com/37624824/160396816-45981468-899e-418e-adfb-02418d450b34.png)

For the receiver's properties, use a Planar shape with a Box profile of size uSize 1 and vSize 1. Set the receiver as an Absorber as shown below.

![image](https://user-images.githubusercontent.com/37624824/160396958-4f70b840-973c-425c-8c1e-e0b6c1f89f37.png)

Now within the Graphics window you must have 3 components, the primary and secondary mirrors along with the absorber. Navigate to the World tab and set-up the sun parameters as shown below. Use Pillbox as the sun shape with thetaMax as 0, set azimuth to 0 and elevation to 90 with irradiance of 1000. For the location, terrain and air keep the default parameters.

![image](https://user-images.githubusercontent.com/37624824/160396993-434eee66-bb1b-41e4-8894-fcf00512f604.png)

Run the simulation by pressing the Run simulation button as shown below

![image](https://user-images.githubusercontent.com/37624824/160397037-f0cda3f5-97d5-439f-a80d-b0957d216038.png)

You can see that the rays coming from the sun are reflect from the primary mirror towards the secondary mirror, and from there, the rays are reflected back down and are highly concentrated on the receiver.  

![image](https://user-images.githubusercontent.com/37624824/160397084-60450060-1592-46ff-88b0-0d86a1e9a8de.png)



