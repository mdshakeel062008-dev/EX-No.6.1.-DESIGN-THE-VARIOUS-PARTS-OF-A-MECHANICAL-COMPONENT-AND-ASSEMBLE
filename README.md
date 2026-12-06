# Experiment 6.1: Fusion 360 Component Design and Assembly

## AIM

To sketch the given drawing with dimensions using Fusion 360.

## REQUIREMENTS

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics with 2 GB or more recommended)
4. Download speed of 2.5 Mbps or faster; upload speed of 500 Kbps or faster

## PROCEDURE

1. Open Document Settings and change the design type from **Part Design** to **Hybrid Design** so you can work with separate components.

<img width="376" height="207" alt="image_01" src="https://github.com/user-attachments/assets/1a70cfd2-3c7b-4d84-b970-aa189394ad47" />

<img width="316" height="168" alt="image_02" src="https://github.com/user-attachments/assets/1d7a6d6e-ec2e-4ae2-8980-83a6d70de743" />


2. Create a new sketch on the XY plane. Draw an octagonal base with these dimensions: top horizontal edge 15.98 mm, bottom horizontal edge 22.00 mm, left and right vertical edges 30.30 mm, top slanting edges 18.85 mm, bottom slanting edges 20.00 mm, top vertical offset 14.10 mm, and bottom vertical offset 17.60 mm. Add six 3.00 mm circles: the top pair 2.75 mm from the centerline and 14.00 mm below the top edge; the middle pair 7.00 mm from the side edges and 10.30 mm below the top corners; and the bottom pair 5.00 mm above the bottom edge. Finally, add a 17.00 mm circle positioned 13.00 mm from the right vertical edge.

<img width="625" height="752" alt="image_03" src="https://github.com/user-attachments/assets/47c21660-f79b-4493-aed7-ad8b587b91b8" />


3. Finish the sketch and extrude the profile by **3 mm**. Choose **New Component**, name it **Base**, and set its appearance to red.

<img width="550" height="440" alt="image_04" src="https://github.com/user-attachments/assets/15966671-221b-4db3-9b24-72d731bcded2" />


4. Hide the Base component. Go to **Utilities → Add-Ins → Scripts**, select **Spur Gear**, and enter: Gear Module = 1.125 mm, Gear Thickness = 3 mm, Root Fillet Radius = 0.1 mm, and Hole Diameter = 3 mm.

<img width="302" height="150" alt="image_05" src="https://github.com/user-attachments/assets/57f8b231-8d84-47c8-863f-72e3cb235ef6" />


<img width="272" height="291" alt="image_06" src="https://github.com/user-attachments/assets/052d1bf8-ebe9-4db4-abaa-e5f544dcbc52" />


5. Create a new sketch on the face of the spur gear. Draw a centre-to-centre slot measuring 31 mm long with an end diameter of 8 mm. Add a 3 mm diameter circle at the opposite end.

<img width="313" height="488" alt="image_07" src="https://github.com/user-attachments/assets/40cec3b5-5ee6-4822-9d7d-ffe8b7833cdc" />


6. Finish the sketch and extrude the shape by **3 mm** using the **Join** operation.

<img width="262" height="452" alt="image_08" src="https://github.com/user-attachments/assets/36d3d329-1c88-4280-9336-ad5e6444298c" />

7. Set the spur gear's appearance to green. Use **Move/Copy** to rotate the gear **90 degrees** so it lies flat on the XY plane.

<img width="281" height="225" alt="image_09" src="https://github.com/user-attachments/assets/dc43c6ed-631e-4c9e-b526-a12535717d49" />


8. Hide all visible components and start a new sketch. Draw the outline for a rod with an inner diameter of 3 mm, an outer diameter of 7 mm, and a total length of 31 mm.

<img width="912" height="307" alt="image_10" src="https://github.com/user-attachments/assets/0760d081-98ea-4ab7-b20b-d5208382454f" />


9. Extrude the rod profile by **3 mm**. Set it as a **New Component** and give it a blue appearance.

<img width="255" height="173" alt="image_11" src="https://github.com/user-attachments/assets/512844e9-21b2-41f2-9df1-822b1bd43ebe" />


10. Hide the rod component. Open another new sketch and draw the profile for the clamp structure using the dimensions shown in the source drawing.

<img width="857" height="532" alt="image_12" src="https://github.com/user-attachments/assets/074585d1-8c66-4b1e-a753-c97ee942cc69" />


11. Finish the sketch, extrude the profile, and set the new clamp component appearance to yellow.

<img width="518" height="282" alt="image_13" src="https://github.com/user-attachments/assets/9d6fb71e-b28c-4390-8854-b1354cda7ebd" />


12. Duplicate each component except for the Base. In the browser tree, right-click each item, select **Copy**, then **Paste**.

<img width="702" height="365" alt="image_14" src="https://github.com/user-attachments/assets/e725bfe5-7a8e-482b-8f2b-d99e1c331d34" />


13. Go to **Assemble → Joint** and connect each component to the Base one by one. Set the motion type to **Revolute** for every joint to allow smooth rotation.

<img width="258" height="456" alt="image_15" src="https://github.com/user-attachments/assets/3a793fa8-fed1-4efb-8f68-da93250532c2" />


## SKETCHES

<img width="605" height="475" alt="image_16" src="https://github.com/user-attachments/assets/8f37c5d2-8786-4349-aeb6-f25e970f3dcd" />


## OUTPUT

<img width="910" height="640" alt="image_17" src="https://github.com/user-attachments/assets/9c3b1ecc-54cf-4f9b-aadd-63ce4634b714" />


<img width="1206" height="308" alt="image_18" src="https://github.com/user-attachments/assets/424eea06-4369-45a8-b45b-6e379c314367" />


## RESULT

Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.
