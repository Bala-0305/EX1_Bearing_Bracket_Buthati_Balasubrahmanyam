EX-No.1 – 3D Modelling and Orthographic Projection of Bearing Bracket

AIM

To design the 3D solid model of the Bearing Bracket in Autodesk Fusion and convert it into orthographic views.

REQUIREMENTS

1. Autodesk Fusion 360
2. Windows 10 / Windows 11 (64-bit)
3. 4 GB of RAM (6 GB or more recommended)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

COMMANDS USED

1. Create Sketch:

Creates constrained 2D profiles on the XY, XZ, or YZ origin planes using Line, Center Diameter Circle, Tangent Arc, and Sketch Dimension tools.

2. Extrude:

Adds or removes 3D solid material from closed sketch profiles using Join, Cut, and Symmetric extent options.

3. Hole:

Creates precision through-holes (Ø16 mm on the rear wall and Ø20 mm on the rounded foot).

4. Rib:

Generates the 10 mm thick triangular stiffening rib connecting the Ø60 mm cylindrical boss to the 15 mm thick rounded foot.

5. Drawing from Design:

Generates aligned Front, Top, Left Side, and Isometric views with ISO dimensions and title block.

PROCEDURE

STEP 1: Identifying the Given Model

Study all dimensions of the Bearing Bracket (overall length 175 mm, width 60 mm, total height 60 mm) and confirm that document units are set to millimeters (mm).

STEP 2: Creating the Central Cylindrical Boss

Create a sketch on the XY plane, draw concentric circles of Ø60 mm and Ø40 mm at the origin, and extrude upward to 60 mm.

STEP 3: Modelling the Right Rounded Foot

On the XY plane (Z = 0), sketch the 50 mm wide foot extending 75 mm from the cylinder center to an R25 mm rounded end with a concentric R10 mm (Ø20 mm) hole, and extrude upward by 15 mm.

STEP 4: Modelling the Left Base and Rear Wall

Create an Offset Plane at Z = 15 mm, sketch the 60 mm wide base extending 60 mm left to the rear wall, and extrude upward by 15 mm. Sketch the rear wall and extrude upward by 30 mm.

STEP 5: Adding Mounting Holes and Stiffening Ribs

Create two Ø16 mm through-holes on the rear wall, spaced 35 mm apart. Add the central web and the 25 mm long triangular rib with 10 mm thickness.

STEP 6: Converting to Orthographic Views

Save the model and select Design > Drawing > From Design (ISO, A3, mm). Place the Front, Top, Left Side, and Isometric views, add centerlines and dimensions, and fill the Title Block.

INPUT
<img width="912" height="657" alt="image" src="https://github.com/user-attachments/assets/83ec50ae-095e-4d27-a2ee-3f008671272d" />

"Bearing Bracket Input Sketch" (bearing-bracket-input-sketch.png)

3D MODEL VIEW
<img width="1487" height="907" alt="image" src="https://github.com/user-attachments/assets/2ee1c78f-292c-48c7-8f90-fabf255bc3c9" />

"Bearing Bracket 3D Model" (bearing-bracket-3d-model.png)

OUTPUT
<img width="1287" height="911" alt="image" src="https://github.com/user-attachments/assets/571c07d4-df2b-46aa-8c39-acf708aa87e2" />

"Bearing Bracket Orthographic Drawing" (bearing-bracket-orthographic-drawing.png)

RESULT

Thus, the 3D solid model of the Bearing Bracket has been designed in Autodesk Fusion and converted into orthographic views.

CREATED BY: BUTHATI BALASUBRAHMANYAM
