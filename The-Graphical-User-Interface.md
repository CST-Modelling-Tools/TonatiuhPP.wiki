The Graphical User Interface (GUI) of Tonatiuh++ is shown in the figure below. It consists of two main regions, the main graphics window and the vertical panel at the right of the screen. The main window is used for the visualization of the scene, while the vertical panel on the left is used for setting up the scene and all related parameters necessary for performing ray tracing simulations. The right vertical panel is divided into two panels, the top and the bottom panel where the user can add the simulation's parameters as seen in the figure.

![image](https://user-images.githubusercontent.com/37624824/160397550-4ed62f5c-0d5e-4352-9ce2-14f89f38acfb.png)

The vertical window on the right has three tabs named: World, Resources and Scene. Figure below shows the contents of the World tab. This includes the nodes that are related to the Location, Sun, Air, Terrain and Camera settings of the simulation. Pressing one of the nodes, i.e. Location , enables its parameters in the bottom vertical panel. For this example related to the Location, the user can add the name of the simulation along with the longitude and magnitude of the location.

![image](https://user-images.githubusercontent.com/37624824/160397588-2b1c859c-4102-43f8-a2e1-b88da76925b5.png)

The Sun node enables the user to fill in the parameters related to the sun position and characteristics as shown in Figure below. This can be done either directly in the bottom vertical panel or by double-clicking on the Sun node. This will open a new pop-up window that can be used for selecting the sun position parameters. For disabling components from being ray-traced, the user can double-click the disabledNodes parameter and this will bring up another pop-up window where the user can exclude components from the simulation as shown below.

![image](https://user-images.githubusercontent.com/37624824/160397653-18c9e716-4216-459f-9166-4fa1fbc1eee2.png)

In Tonatiuh++ an actual sun can be seen in the graphics window as shown in Figure below. The position of the sun actually moves according to the settings of the azimuth and elevation in the Sun panel.

![image](https://user-images.githubusercontent.com/37624824/160397686-30322728-a4d7-436f-a494-bfd4cab86ee4.png)

Within the Air node, the user can select the air attenuation model that will be used in the ray tracing simulations as shown in Figure below.

![image](https://user-images.githubusercontent.com/37624824/160397725-d5bf4a71-f32e-43c9-9948-3a33cd4e5ca2.png)

The Terrain node is used for setting up the land glyph related to the simulation. The default terrain is a rectangular flat grid. The user can define a user defined terrain by importing a desired terrain that is described as a .obj file. The example shown in Figure below shows an imported .obj terrain of a hilly area.  

![image](https://user-images.githubusercontent.com/37624824/160397755-52e83eba-845b-41bf-a59c-cf498538d873.png)

Finally, the Camera node indicates the scene viewing characteristics as shown in Figure below.

![image](https://user-images.githubusercontent.com/37624824/160397792-6965cfa3-933b-4234-a3bb-f97e025047ed.png)

Within the Scene tab at the top of the right vertical panel the user can develop the scene for the ray tracing simulations. This is the place where the user can add all the components of the simulation, select the materials, geometrical shapes, define the optical characteristics etc. as shown in Figure below. The figure shows a simple example of a Cassegrain reflector set-up and simulation.

![image](https://user-images.githubusercontent.com/37624824/160397832-d8f99d3e-9fbb-4816-abca-db1b6e45ca59.png)

On the top left corner of the screen, three significant buttons can be found, the Run simulation button, the Flux Analysis button and the Scripting button. Figure below shows the dialog-box that comes-up when pressing the run button. The ray-tracing characteristics as well as file exporting characteristics can be set-up here as shown below.

![image](https://user-images.githubusercontent.com/37624824/160397989-fcbea3b7-de63-473d-87fb-30fef2135468.png)

The Flux Analysis button will also bring-up a new window where the user can perform flux analysis on surfaces as shown in Figure below.

![image](https://user-images.githubusercontent.com/37624824/160398036-b138e5f9-662e-4485-9f45-40af088d655c.png)

The Scripting button brings-up a window where the user can write a script to automatically design fields, perform simulations, alter and change parameters of the simulations interactively etc.

![image](https://user-images.githubusercontent.com/37624824/160398068-a678683c-9372-4361-89d7-f7801386ccb4.png)


