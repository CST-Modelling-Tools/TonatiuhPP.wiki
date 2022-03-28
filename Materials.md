Currently, Tonatiuh++ has a list of five materials that the user can choose from, these are: Transparent, Virtual, Absorber, Specular, Fresnel (Unpolarized). Figure below shows an example of using the Fresnel (Unpolarized) as the material on a flat surface. 

![image](https://user-images.githubusercontent.com/37624824/160430075-8533c21f-22b0-413e-b859-dbc31aae33be.png)

The materials drop down menu is shown below in the Figure below.

![image](https://user-images.githubusercontent.com/37624824/160430106-06d0c8e0-f53b-4a14-8396-2d791ba019e4.png)

For each one of the materials the parameters to set are shown in the Figures that follow.

**Transparent**

![image](https://user-images.githubusercontent.com/37624824/160430440-46d6dd60-cac2-405d-9b0d-811ccf63e913.png)

**Virtual**

![image](https://user-images.githubusercontent.com/37624824/160430466-5ada7144-b7f7-4ec2-b6b7-4e4125aa98e1.png)

**Absorber**

![image](https://user-images.githubusercontent.com/37624824/160430554-216d4f6a-d368-4993-8927-28fcc7fa2d59.png)

**Specular**

![image](https://user-images.githubusercontent.com/37624824/160430586-aa2151ad-8c43-4440-b481-40e1a3d86694.png)

**Unpolarised**

![image](https://user-images.githubusercontent.com/37624824/160430634-5a477126-e5f4-4a2b-a321-5603aebe3985.png)

For the transparent, virtual and absorber materials the user does not have to enter any parameters. Absorber is considered as a perfect absorber material, Transparent is considered as a perfect transparent material and Virtual is considered as a material in which the rays can pass through (without changing any of their characteristics) from one side but cannot go through from the other side of the virtual surface. This can be considered as the light analogous of a mechanical one-way check valve. For the Specular material, the user can set the reflectivity of the material, the distribution (Gaussian or Pillbox) and the slope error radians. For the Fresnel (unpolarized) material the user needs to set the refractive index if the front (nFront) and the back (nBack) of the surface, the distribution (Gaussian or Pillbox) and the slope error radians.  

