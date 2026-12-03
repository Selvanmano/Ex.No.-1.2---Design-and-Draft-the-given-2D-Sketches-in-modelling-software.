# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.
##DATE: 09:10:26

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE
Step 1: Document Setup and Workspace Selection 
1. Open Autodesk Fusion 360. 
2. Click on New Design and ensure the active unit system is set to Millimeters (mm) (check 
under Document Settings in the browser tree). 
3. Select Create Sketch from the SOLID toolbar and choose the XY Plane (Front Plane) as the 
sketching surface.
<img width="575" height="651" alt="image" src="https://github.com/user-attachments/assets/b44bd064-ee31-4073-bf31-579456ddc8fe" />
Step 2: Drawing Centerlines & Establishing Origin 
1. Press L for the Line tool, press X to toggle Construction Mode. 
2. Draw a vertical axis line passing through the Origin (0,0) and extend it vertically. 
3. Draw a horizontal axis line passing through the Origin (0,0) to serve as the main horizontal 
center axis. 
4. Set precise center points relative to the origin (0,0): 
Central Hub: Located directly at the origin (0,0). 
Top-Right/Bottom-Right Hole Centers: Set at horizontal offset X = 50mm and vertical offsets 
Y = 60mm and Y = - 60mm 
Top-Left/Bottom-Left Hole Centers: Set at horizontal offset X = - 50mm Right Middle Center: 
X = 50 + 20 = 70mm 
and vertical offsets Y = 60mm and Y = - 60mm 
Middle Side Hole Centers (Left & Right): Positioned along the horizontal center axis (Y = 0) 
Left Middle Center: X = - (50 + 20) = - 70mm
<img width="542" height="495" alt="image" src="https://github.com/user-attachments/assets/0529681f-48f7-41a1-b208-41987908ad6c" />
Step 3: Constructing the Central Hub Features 
1. Press C (Circle Tool) and disable construction mode (X). 
2. At the Origin (0,0): 
Draw the central inner circle with Radius R15 (Diameter = 30mm). 
Draw the middle concentric circle with Radius R21 (Diameter = 42mm). 
Draw another concentric circle with Radius R32 (Diameter = 64mm). 
Draw the outer concentric circle with Radius R40 (Diameter = 80mm). 
3. Web/Spokes and Slots Construction: 
*Create two vertical construction lines spaced 6mm apart (3mm on each side of the central 
vertical centerline) to define the vertical slot boundary. 
*Draw radial lines at 60 increments between the R21 and R32 circle bounds to form the 6 
segment slots. 
*Alternatively, create one radial spoke feature and use Create > Circular Pattern around the 
center point (0,0) with Quantity = 6.
<img width="242" height="287" alt="image" src="https://github.com/user-attachments/assets/4dfb8fea-a4b8-47bb-913d-eaa9f6c0f8e6" />
<img width="465" height="398" alt="image" src="https://github.com/user-attachments/assets/575dd344-119c-4591-9808-ee5b13a5852e" />
Step 4:Drawing Outer Circular Bosses and Holes 
1. Top-Left & Bottom-Left Bosses: 
At center (-50, 60): Draw inner circle with R15 and outer arc/cirde with R21. 
At center (-50, 60): Draw inner circle with R15 and outer arc/circle with R21. 
2. Middle Left & Right Bosses: 
At center (70, 0): Draw inner circle with R15 and outer arc/circle with R20. 
0 At center (-70, 0): Draw inner circle with R15 and outer arc/circle with R20.
<img width="492" height="563" alt="image" src="https://github.com/user-attachments/assets/f0ff5f91-4f85-41d9-841e-5c1daea95b60" />
Step 5: Connecting Profiles with Tangent Arcs & Fillets 
1. Outer Side Slanted Boundary: 
Draw tangent lines connecting the outer arc of the top boss (R21) to the middle side boss (R20) 
on left side. 
Apply the Tangent Constraint between each straight line and the corresponding arcs. 
2. Inner Concave Transition Arcs: 
*Between top bosses (R21) and central outer boundary (R40): Create fillet arcs of Radius R16 
and Radius R20 using Fillet or 3-Point Arc with Tangent Constraint applied to both connecting 
curves. 
*Between bottom bosses (R21) and central outer boundary (R40): Create fillet arcs of Radius 
R20 tangentially connecting the geometry. 
*Between middle side bosses (R20) and top/bottom outer arcs: Apply tangent connection arcs
<img width="261" height="420" alt="image" src="https://github.com/user-attachments/assets/1bb0a62e-cc96-48c3-968b-00466e1baaf6" />
<img width="572" height="622" alt="image" src="https://github.com/user-attachments/assets/189d2425-d94d-4212-b211-5088f619ec42" />
Step 6: Trimming and Final Constraint Checking  
1 Press T (Trim Tool) to remove unwanted construction arcs/segments inside the outer 
boundary. 
2 Check that all sketch entities turn black (indicating the sketch is Fully Constrained). Verify all 
dimensions: 
o Center distances: 50mm, 60mm, 20mm, and vertical slot width 6mm. 
o Radii: R15, R16, R20, R21, R40
<img width="247" height="310" alt="image" src="https://github.com/user-attachments/assets/7f02a20c-4e9e-426b-b64f-0fc2b0b986b8" />
<img width="575" height="550" alt="image" src="https://github.com/user-attachments/assets/81e68200-c3fb-4d5b-b22a-c8e6c3ab2b4c" />
Step 7: Mirroring the top-left side to down-left side 
1. Select Tool and Objects: Go to Create > Mirror in the Sketch menu, ensure Objects is 
active, and select the top feature geometry (R21 outer, R20 middle and R30 inner circles, along 
with the connecting tangent lines located 60.00mm vertically above the center line). 
2. Set Axis and Apply: Click Mirror Line in the dialog box, select the horizontal center line 
(passing through the R20/R30 lower-left circles and R40/R32 right slot feature), and click OK to 
generate the symmetrical lower geometry.
<img width="547" height="597" alt="image" src="https://github.com/user-attachments/assets/da0b5b6d-a640-4276-b919-0990b8e237d5" />
Step 8: Mirroring the left side to the right side 
1. Select Tool and Objects: Go to Create > Mirror in the Sketch menu, ensure Objects is active, 
and select the entire left-side geometry (R20/ R15 middle-left circles, top/bottom outer profile 
contours, top circles with R21, R20, R15 and bottom circles located 50.00mm and 20. 00mm 
horizontally from the center axis). 
2. Set Axis and Apply: Click Mirror Line in the dialog box, select the vertical green Y-axis center 
line (passing through the center of the R40, R32, R21, and R16 slot feature), and click OK to 
generate the symmetrical right-side geometry.
<img width="543" height="391" alt="image" src="https://github.com/user-attachments/assets/cba827c2-838b-4187-bb30-65fab0c8eacd" />
Step 9: Check the complete outline. 
1. Make sure all the required circles, arcs, holes and internal cut-outs are present and properly 
connected. 
2. After checking the sketch, click Finish Sketch. 
3. The completed 2D sketch is then ready for the required drafting
<img width="247" height="146" alt="image" src="https://github.com/user-attachments/assets/41d31d6f-ba6c-42a8-9f2c-66173be982cd" />
 ## OUTPUT
 <img width="572" height="496" alt="image" src="https://github.com/user-attachments/assets/b06f1150-cad4-45bc-ad27-5f94da13f601" />
<img width="572" height="398" alt="image" src="https://github.com/user-attachments/assets/a4df1fc2-de17-440c-b918-3845795d8f48" />
 ## RESULT
RESULT:  
Thus, the given mechanical component was successfully sketched, modelled and drafted using 
Autodesk Fusion 360.
