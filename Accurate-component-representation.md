Accurate representation of the heliostat's tracking mechanism is essential for maximizing the accuracy of the simulations, especially for large heliostat fields where the last rows of heliostats can be kilometers away from the receiver. Inadequate representation of the actual mechanics involved in the tracking system results in poor aiming accuracy and thus to misleading efficiency calculations, excessive spillage, wrong flux calculations, etc. Within Tonatiuh++, the possibility of representing accurately the tracking mechanism is provided. As an example, Figure below illustrates the heliostat design of CSIRO along with geometrical details related to its two axis tracking system.

![image](https://user-images.githubusercontent.com/37624824/160418484-5d3dc19b-c6f8-4845-b812-2c5b1f8b969d.png)
![image](https://user-images.githubusercontent.com/37624824/160418504-9bf76ffa-9f5c-428b-930c-0483bbc7c3d9.png)

The tracking system can be accurately represented in Tonatiuh++, as this gives the possibility of including all the parameters related to the actual mechanics. Figure below provides a close-up view of the Tonatiuh++ window where the user can set the exact geometrical characteristics of the tracking mechanism.

![image](https://user-images.githubusercontent.com/37624824/160418584-1d9c7fba-a48e-4968-b7ca-df9551aac147.png)

Figures that follow show the detailed heliostat geometry on different tracking positions. The frame of the heliostat along with the exact tracking components is loaded as an .obj file within Tonatiuh and the mirror facet is then attached on the frame. This procedure is taken care full automatically for the entire field by scripting. Notice that the actual tracking mechanics are moving in accordance with the heliostat tracking movement.

![image](https://user-images.githubusercontent.com/37624824/160418623-4860ae5d-95a7-4c58-95d7-73d961368c52.png)
![image](https://user-images.githubusercontent.com/37624824/160418708-66f8ef38-f069-4762-9951-0088efcb8d67.png)
![image](https://user-images.githubusercontent.com/37624824/160418723-56e18de5-5c49-4597-b5ea-8ae0adaffe28.png)
![image](https://user-images.githubusercontent.com/37624824/160418738-2b354ec4-d3bf-43eb-8d1f-8d49f03f2f66.png)

