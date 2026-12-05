# **EX. NO. 3.2: CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION**

## **AIM**

To create a 3D model from the given orthographic projection.

## **REQUIREMENTS**

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## **PROCEDURE**

1. Launch Autodesk Fusion 360 and start a new design. Switch to the Front view (XY Plane), then choose **Create Sketch**.

<img width="486" height="172" alt="image" src="https://github.com/user-attachments/assets/b5bec4a8-099a-4ce4-b2d3-90ded404951c" />


2. Add horizontal and vertical construction lines through the origin. Use **Centre Point Arc** to create an arc with a 110 mm radius centred at the origin, then close the profile with a 220 mm horizontal line along the bottom.
3. In the same sketch, draw a 120 mm wide by 60 mm high rectangle at the centre, with its bottom edge aligned to the horizontal line. Dimension the rectangle with **Sketch Dimension**, then finish the sketch.
4. Choose **Extrude** and select the outer arc profile, excluding the rectangle. Set the distance to 150 mm and the direction to **Symmetric**, then confirm.
5. Choose **Extrude** again and set the operation to **Cut**. Select the central 120 mm × 60 mm rectangle, set the extent to **Through All**, and confirm the cut through the 150 mm thick body.

<img width="357" height="471" alt="image" src="https://github.com/user-attachments/assets/5936a29b-a42d-426d-87af-2db60ec2eb9b" />


6. Switch to the Top view (XZ Plane) and start a new sketch. Draw a horizontal centreline through the origin.
7. Mark points 150 mm to the left and right of the centre. At each point, draw a Ø40 mm circle and a concentric circle with a 60 mm radius.
8. Connect the outer circles with lines along their top and bottom edges to form a slot-shaped outline. Trim the extra segments, then finish the sketch.


<img width="691" height="562" alt="image" src="https://github.com/user-attachments/assets/06b25a7c-c633-4e23-9949-d4f465ffa5fe" />



9. Choose **Extrude** and select the slot-shaped region, leaving the Ø40 mm holes open. Set the distance to 30 mm, choose **Join**, and confirm to create the base tabs.

<img width="685" height="787" alt="image" src="https://github.com/user-attachments/assets/ee510dcd-c3fb-4543-acae-323d4b8c1121" />




10. Start a sketch on the arch’s top face or the Top view (XZ Plane). Draw a centred Ø20 mm circle with the **Center Diameter Circle** tool, then finish the sketch.
11. Use **Extrude** with the **Cut** operation to create the Ø20 mm hole through the top of the arch.
12. Verify the dimensions: 300 mm centre distance, 420 mm overall length, Ø40 mm and Ø20 mm holes, R60 and R110, a 120 mm × 60 mm opening, 30 mm base thickness, 150 mm width, and 110 mm height. Save the model with the required file name.
13. Create an ISO-standard drawing in the Drawing workspace. Include Front, Top, Right, and Isometric views. Add the dimensions, review the views, and save the drawing.

## **INPUT**

<img width="722" height="501" alt="image" src="https://github.com/user-attachments/assets/25995210-1411-4131-9bd3-a928bfb2ccfa" />



## **OUTPUT**

<img width="690" height="462" alt="image" src="https://github.com/user-attachments/assets/8daaab11-adb2-4f06-8a8a-722d6fbc49eb" />
<img width="688" height="513" alt="image" src="https://github.com/user-attachments/assets/60aeb5f2-18c6-4977-b488-1e5a99e0a985" />





## **RESULT**

Thus, the 3D model is created from the orthographic projection.
