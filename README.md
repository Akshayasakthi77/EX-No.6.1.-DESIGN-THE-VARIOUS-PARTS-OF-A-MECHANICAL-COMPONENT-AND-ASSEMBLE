# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1. Creating the base plate
1. Open Autodesk Fusion 360 and create a new design.
2. Select the XY plane and click on Create Sketch.
3. Draw the required base plate profile using the Line and Rectangle tools.
4. Use the Trim tool to remove unwanted portions and form the required outline.
5. Apply the necessary dimensions using the Sketch Dimension tool.
6. Click Finish Sketch.
7. Select Extrude and provide the required thickness to create the base plate.
8. Add holes at the required positions using the Circle tool and Extrude Cut.
9. Finish the base plate and save it as a separate component.
    
2. Creating the gear-shaped rotating links
   
1. Create a new component for the first rotating link.
2. Select the top face or XY plane and create a sketch.
3. Draw a circular profile using the Circle tool.
4. Draw a narrow rectangular extension connected to the circular profile to form the lever arm.
5. Use the required dimensions to define the length and width.
6. Create gear teeth around the circular portion using a suitable tooth profile and Circular Pattern.
7. Add a central hole for the rotating shaft.
8. Finish the sketch and use Extrude to provide thickness.
9. Repeat the same procedure to create the second gear-shaped rotating link.
    
3. Creating the connecting rods

1. Create a new component and select the XY plane.
2. Start a sketch and draw a long, narrow rectangular profile.
3. Add circular holes at both ends of the rod to accommodate the pivot joints.
4. Apply the required dimensions and constraints.
5. Finish the sketch and extrude the profile to the required thickness.
6. Repeat the procedure to create the remaining connecting rods.
7. Save each rod as a separate component.
   
4. Creating the long operating arms
   
1. Create a new component for the operating arm.
2. Select the XY plane and start a sketch.
3. Draw the long rectangular arm using the Line or Rectangle tool.
4. Create the required bends or stepped portions according to the model.
5. Add circular holes at the connection points.
6. Apply dimensions to maintain the required length and width.
7. Finish the sketch and extrude it to the required thickness.
8. Repeat the process to create the second operating arm.
   
5. Creating the pivot pins and joints
  
1. Create a new component for the pivot pins.
2. Start a sketch on the XY plane.
3. Draw circles of the required diameter using the Circle tool.
4. Extrude the circles to create cylindrical pins.
5. Create separate pins for the connecting rod and operating arm connection points.
6. Use the Fillet tool to smooth sharp edges if required.
  
6. Assembling all the components

1. Open the assembly design in Fusion 360.
2. Insert all the previously created components into the design.
3. Position the base plate at the centre of the assembly.
4. Right-click the base plate in the Browser and select Ground to keep it fixed.
5. Place the two gear-shaped rotating links on the base plate.
6. Position the connecting rods between the rotating links and the operating arms.
7. Place the two long operating arms at the required positions.
8. Align all the holes and pivot points carefully.
9. Check that the components are properly positioned without unwanted interference.
    
7. Applying joints to the assembly
   
Joints are important because they control the movement of the individual components.
1. Select Solid → Assemble → As-Built Joint.
2. Select the base plate and the first rotating link.
3. Choose Revolute Joint to allow the rotating link to rotate around its pivot.
4. Repeat the process for the second rotating link.
5. Apply Revolute Joints between the connecting rods and the rotating links.
6. Apply Revolute Joints between the connecting rods and the operating arms.
7. Connect the remaining pivot points using suitable Revolute Joints.
8. Use Rigid Joints for components that must remain fixed together.
9. Check the joint positions and correct their alignment if necessary.

8. Applying gear relationships
   
1. Identify the two meshing gear portions.
2. Check whether their teeth are properly aligned.
3. Open the Assemble menu and locate the Motion Link command.
4. Select the two relevant Revolute Joints.
5. Enter the appropriate rotation relationship based on the gear tooth counts.
6. Check the direction of rotation.
7. Confirm the relationship and test the gear movement.
This step is applicable if the two gear portions are intended to rotate together through meshing teeth.

9. Testing the movement of the mechanism
    
1. Open the Browser and expand the Joints folder.
2. Right-click the required Revolute Joint.
3. Select Drive Joint.
4. Enter a suitable angular value to test the movement.
5. Observe the rotation of the gear-shaped links.
6. Check whether the connecting rods and operating arms move correctly.
7. If any component moves incorrectly, edit the corresponding joint and correct its alignment.
8. Ensure that the components do not collide during movement.
Autodesk provides the Drive Joints feature to test component motion in an assembly. 
Autodesk Help+1

10. Applying appearance and finishing
1. Select the base plate and open the Appearance tool.
2. Apply a dark blue colour to the base plate.
3. Apply a golden yellow colour to the rotating links.
4. Apply a green colour to the connecting rods.
5. Apply a reddish-brown colour to the operating arms.
6. Adjust the appearance of the pivot pins and other small components.
7. Change the camera view to Isometric View.
8. Use Zoom to Fit to display the complete assembly.
## INPUT: 
<img width="1377" height="817" alt="Screenshot 2026-12-07 080429" src="https://github.com/user-attachments/assets/d6bbfe19-d6ec-43c9-8512-be86063184ae" />

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
![Uploading Screenshot 2026-12-07 080007.png…]()


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
