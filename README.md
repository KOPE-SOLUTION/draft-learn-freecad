# FreeCAD Beginer Step by Step

## Part 1 - Sketch to 3D Solid

0. New Sketch with xy plane
1. Create ractangle with dimension : W=100mm, H=70mm
2. Define dimension between origin and conner of rectangle : W=30mm, H=20mm (Fully constrained)
3. Create circle with dimension : D=30mm
4. Define dimension between left edge of ractangle and center of circle : 60mm.
5. Define dimension between buttom edge of ractangle and center of circle : 70/2mm.
6. Exit from sketch and Pad to 3D with : Length=30mm.

## Part 2 - Constrain

1. Try to edite dimension : W=100mm to W=150, and view 3D (The Circle is not have effect) 
2. Try more.
3. Select point left-buttom conner of rectangle, and Select point right-top conner of rectangle, and Select center of circle.
4. Choose Symmetric Constraint or (S)
5. Try to edite dimension : W=100mm to W=150, and view 3D again.
6. Remove Dimension with origin, and Select point left-buttom conner of rectangle.
7. Choose Coincident Constraint or (C)
8. Try to choose Fillet and Chamfer.

<br>

0. New Sketch with xy plane
1. Choose Centered Rectangle.
2. Select point origin and define dimension : W=120mm, H=100mm.
3. At Tasks, Constraints, Settings, Checkbox at Auto remove redundant constraints.
4. Try Coincident Constraint or (C), Symmetric Constraint or (S) and Equal Constraint or (E).
5. Define Dimension between Circle and Circle : 70mm

![Part2 Constrain](images/part2/part-2-constrain.png)

6. Create new 2 Circle with use Equal Constraint or (E) and Symmetric Constraint or (S).
7. Define Dimension : W=15mm, H=15mm (Follow image)

![Part2 Constrain2](images/part2/part-2-constrain2.png)

8. Exit from Sketch and .Pad to 3D with : Length=15mm.

## Part 3 - Pocket tools & External Geometry

0. New Sketch at the top face of 3D.
1. Create Rectangle with Centered Rectangle with dimension : W=50mm, H=100mm
2. Exit from sketch and try to edit 3D model.
3. Choose External Projection
4. Select conner of rectangle and position that selected External Projection
5. Try to chang dimension of 3D model
6. Chossed Pad  to 3D with : Length=30mm.
7. Top face Use slot with R=15mm and length of center is 40mm.
8. Choose Pocket with length=15mm

![part3-1](images/part3/part-3-poket-tool-and-extension-geometry.png)

9. Sketch base with some side and select External Projection and Draw circle D=20mm. folow by image.
10. Choose Pocket with length=5mm

![part3-2](images/part3/part-3-2.png)

![part3-3](images/part3/part-3-3.png)

![part3-4](images/part3/part-3-4.png)

## Part 4 - Revolve, Groove & Polar Pattern

0. New Sketch with xz plane

1. Sketch folow by image and exit for sketch.

![part4-1](images/part4/part-4-1.png)

2. Choose Revolve

![part4-2](images/part4/part-4-2.png)

3. New Sketch with xz plane.
4. Select External Projection
5. Draw Circle with D=10mm.
6. Chose Toggle Section View.
7. Two Center poin has vertical constraint.

![part4-3](images/part4/part-4-3.png)

![part4-4](images/part4/part-4-4.png)

8. New Sketch with xz plane.
9. Select External Projection

![part4-5](images/part4/part-4-5.png)

![part4-6](images/part4/part-4-6.png)

<br>

0. New Sketch with xy plane.
1. Create Circle with D=100mm.
2. Pad

![part4-7](images/part4/part-4-7.png)

3. New Sketch at top of circle

![part4-8](images/part4/part-4-8.png)

4. Pocket.
![part4-9](images/part4/part-4-9.png)

5. Sketch, External Projection, Create circle with D=15mm.
ุ6. Pocket with Length=5mm.
7. Select Pocket and Pocket001 with Polar Pattern

![part4-10](images/part4/part-4-10.png)

![part4-11](images/part4/part-4-11.png)

8. Try to change hole size and length of pocket.

## Part 5 - Rectangular Pattern & Mirror

0. New Sketch with xy plane.
1. Draw Rectangle.

![part5-1](images/part5/part5-1.png)

2. Pad with length=20mm.
3. Sketch on top of rectangle.

![part5-2](images/part5/part5-2.png)

4. Pocket with to first.
5. Sketch on top of rectangle, External Projection, Create Cicle with D=15mm.
6. Pocket with length=5mm.

![part5-3](images/part5/part5-3.png)

7. Select Pocket and Pocket001 with Linear Pattern

![part5-4](images/part5/part5-4.png)

![part5-5](images/part5/part5-5.png)

8. Try change hole and morre, delete for LinearPattern
9. Select Pocket and Pocket001 with Multi-Transform

![part5-6](images/part5/part5-6.png)

![part5-7](images/part5/part5-7.png)

<br>

0. New Sketch with xy plane.
1. Create Rectangle with Rounded corners(U) : W=100mm, H=70mm, R=10mm.
2. Pad with length=20mm.
2. Sketch at top face of Rectangle, Draw slot with L=30mm, R=7mm, Use Symmetric Constraint or (S)

![part5-8](images/part5/part5-8.png)

3. Pocket with Type=To first.
4. Sketch at top face of Rectangle, External Projection, Create Slot with 10mm.

![part5-9](images/part5/part5-9.png)

5. Pocket with Length=5mm.
6. Select Pocket and Pocket001 with Mirror.

![part5-10](images/part5/part5-10.png)

7. Try to change Size of Slot and more.

## Part 6 - Selection and MultiTransform

0. Try Select option, New Sketch with xy plane.
1. Draw circle with D=200mm.
2. Pad with Length 20mm.
3. Sketch at top face of Circle, External Projection, Draw Rectangle with Rounded corners : W=10mm, H=10mm, R=2mm., Coincident Constraint (C)

![part6-1](images/part6/part6-1.png)

4. Pocket with Type=Up to face.
5. Chose fillet with Radius=2mm.
6. Select Pocket and fillet with Multi-Transform

![part6-2](images/part6/part6-2.png)

![part6-3](images/part6/part6-3.png)

7. Sketch at top face of Circle, Draw Rectangle with Rounded corners : W=10mm, H=10mm, R=3mm.

![part6-4](images/part6/part6-4.png)

8. Pad with Length=5mm.
9. Select Pad001 with Multi-Transform.

![part6-5](images/part6/part6-5.png)

![part6-6](images/part6/part6-6.png)

## Part 7 - Complex Sketching & Multi-Mirror 

0. New Sketch with xy plane.
1. Draw Rectangle, Slot, Use Symmetric Constraint (S).

![part7-1](images/part7/part7-1.png)

2. Trim, Horizontal(H)/Vertical(V) Constrain, Equal Constrain (E), Coincident Constraint (C)

![part7-2](images/part7/part7-2.png)

3. Pad with Length=5mm.
4. Sketch, Draw Circle, Polyline, Tangent/Collinear Constrint (T), dimesion, Trim

![part7-3](images/part7/part7-3.png)

5. Pocket

![part7-4](images/part7/part7-4.png)

6. Fillet.

![part7-5](images/part7/part7-5.png)

7. Select Body and Use Mirror.

![part7-6](images/part7/part7-6.png)

![part7-7](images/part7/part7-7.png)

<br>

0. New Sketch with xy plane.
1. Create Rectangle and Fillet, (D) or Dimension R=10mm.
2. Draw Circle with D=30mm, More Circle with D=5mm.

![part7-8](images/part7/part7-8.png)

3. Trim, Dimension, Coincident Constraint (C)

![part7-9](images/part7/part7-9.png)

4. Pad with Length=5mm.
5. Sketch at top face of Rectangle, External Projection, Draw two circle and two line.

![part7-10](images/part7/part7-10.png)

6. Trim, and Delete Constraint 6 and 5.

![part7-11](images/part7/part7-11.png)

7. Define Horizontal/Vertical Constraint.
8. Pad with Length=10mm.

![part7-12](images/part7/part7-12.png)

9. Select Body with Multi-Transform.

![part7-13](images/part7/part7-13.png)

![part7-14](images/part7/part7-14.png)

## Part 8 - Thickness, Text Engrave & Datum Plane

0. New Sketch with xy plane.
1. Create Rectangle : W=100mm, H=70mm.
2. Pad with Length=50mm.
3. Chamfer with Size=30mm.

![part8-1](images/part8/part8-1.png)

4. Sketch with Seface that done Chamfer, External Projection, Create Rectangle with Rounded corners : W=50mm, H=25mm, R=5mm, Symmetric Constraint or (S)

![part8-2](images/part8/part8-2.png)

![part8-3](images/part8/part8-3.png)

5. Delete Chamfer and Sketch001
6. Select Pad at Model and Thickness.

![part8-4](images/part8/part8-4.png)

![part8-5](images/part8/part8-5.png)

7. Delete Thickness, and then try select 2 face with Thickness.

![part8-6](images/part8/part8-6.png)

![part8-7](images/part8/part8-7.png)

![part8-8](images/part8/part8-8.png)

7. Delete Thickness, and Chamfer with Size=30mm.

![part8-9](images/part8/part8-9.png)

8. Thickness with 3mm.

![part8-10](images/part8/part8-10.png)

9. Change Part Design to Draft.

![part8-11](images/part8/part8-11.png)

![part8-12](images/part8/part8-12.png)

![part8-13](images/part8/part8-13.png)

10. Draf to Sketch.

![part8-14](images/part8/part8-14.png)

11. Change Sketch to Part Design.

![part8-15](images/part8/part8-15.png)

12. Drag Sketch001 to Body

![part8-16](images/part8/part8-16.png)

13. Pad with Length=2mm.
14. Fillet with Radius=15mm.

![part8-17](images/part8/part8-17.png)

15. Sketch at back face of Rectangle, Draw Two Circles with Vertical Constraint (V), Draw 2 Lines with Horizontal Constraint (H), Simamtric Constraint (S)

![part8-18](images/part8/part8-18.png)

16. Use External Projection, Dimesion, Trim.

![part8-19](images/part8/part8-19.png)

17. Pocket with Type=To first
18. Select to face, Select Datum Plane, Around X-axis=90Degree.
19. Select Pocket and Use , Plane=Select reference..., select Datum Plane.

![part8-20](images/part8/part8-20.png)

## Part 9 - Custom Datum Planes

0. New Sketch with xy plane.
1. Create Rectangle : W=150mm, H=100mm.
2. Pad with Length=10mm.
3. Sketch on top face of Rectangle, External Projection.

![part9-1](images/part9/part9-1.png)

4. Pad with Length=20mm.
5. Select Pad001, and Use Mirror, Plane=Base YZ-plane.
6. Sketch on top face left of Rectangle, Draw Circle D=10mm, External Projection, Draw Line with Construction Geometry, Use Symmetric Constraint (S), Define Dimension.

![part9-2](images/part9/part9-2.png)

7. Pad with Length=10mm.
8. Select Pad002, and Mirror with Plane=Base XZ-plane.
9. Sketch on top face rigth of Rectangle, Draw Slot with W=40mm, R=4mm, Use Symmetric Constraint (S).

![part9-3](images/part9/part9-3.png)

10. External Projection, Dimension=2mm.

![part9-4](images/part9/part9-4.png)

11. Pocket with Length=5mm.
12. Select 2 Points, Datum Plane .

![part9-5](images/part9/part9-5.png)

13. Select Poket at Model, Use Mirror with Plane=Select reference..., Select Datum Plane.
14. We can Try with 4 points for create Datum Plane.

![part9-6](images/part9/part9-6.png)

15. Select Datum and Sketch, Draw Circle, Toggle Section View.
16. Draw Line, Coincident Constraint (C), Trim

![part9-7](images/part9/part9-7.png)

17. Groove with Axis=Horizontal sketch axis.
18. Select face create Datum Plane withIn Z-drection=-15mm.

![part9-8](images/part9/part9-8.png)

19. Select Datum and Sketch,Toggle Section View, External Projection, Draw Circle D=10mm.
20. Pocket with Length=25mm.

![part9-9](images/part9/part9-9.png)

## Part 10 -  Loft & Sweep with Datum Planes

0. New Sketch with xy plane.
1. Draw Polygon by Select Hexagon with R=50mm.
2. Show Origin and Select Datum Plane with In Z-direction=50mm.

![part10-1](images/part10/part10-1.png)

3. Sketch on DatumPlane, Create Polygon R=30mm, Coincident Constraint (C).
4. Select Additive Loft Click First Profile, Add Section, Sketch001.

![part10-2](images/part10/part10-2.png)

5. Undo, Choose Sketch001 and Select Datum Plane with In Z-direction=50mm.
6. Select Sketch, and Press Crl+C, Select only Sketch, then Press Crl+V, and then move to body.

![part10-3](images/part10/part10-3.png)

7. Select Sketch002, and Set Attachment S... (Follow by Image)

![part10-4](images/part10/part10-4.png)

8. Select Sketch for first profile, Additive Loft, Add Section by Choose Sketch001, and then Add Section by Choose Sketch002.

![paart10-5](images/part10/part10-5.png)

9. Try to modify at Sketch001, with Around X-axis=15Degree.

![part10-6](images/part10/part10-6.png)

10. Select top face and Use Thickness with 3mm.

![part10-7](images/part10/part10-7.png)

<br>

0. New Sketch with xy plane.
1. Draw Circle with D=40mm, And Draw Circle with D=40mm.
2. New Sketch with xz plane.
3. Draw Polyline, Fillet with Dimension=50mm, Line with Lenght=50mm.

![part10-8](images/part10/part10-8.png)

![part10-9](images/part10/part10-9.png)

4. Select Sketch at Body and Use Aditive Pipe, Select Object and Select line of Sketch001.

![part10-10](images/part10/part10-10.png)

5. New Sketch with xy plane.
6. Toggle Section View.
7. Draw Rectangle with W=100mm, H=100mm, R=15mm, And 4 Circle with D=10mm. like image.

![part10-11](images/part10/part10-11.png)

8. Pad with Reversed and Length=10mm.

![part10-12](images/part10/part10-12.png)

9. Use Carbon Copy(But Not Work), Try Open Sketch002 and Ctrl+A, then Ctrl+C, Next, Open Sketch003 And Press Ctrl+V.
10. External Projection, Delete Constraint that can't move, Use Symmetric Constraint (S).

![part10-13](images/part10/part10-13.png)

## Part 11 - Carbon Copy vs Copy/Paste Sketches

0. New Sketch with xy plane.
1. Draw Triangle with R=50mm, Corner=90Degree.
2. Pad with Length 20mm.
3. Base of Rectangle face Sketch, Draw slot L=20mm, 0Degree, R=2mm, Define Dimension.
4. Draw Circle with R=10mm, Define Dimension.

![part11-1](images/part11/part11-1.png)

![part11-2](images/part11/part11-2.png)

5. Select Sketch001, Press Crl+C, Select Only Skech001 follow by Image.

![part11-3](images/part11/part11-3.png)

6. Press Crl+V, Move to Body, Select Sketch002, At Map Mode Click FlatFace.

![part11-4](images/part11/part11-4.png)

7. Select Plane, Select Face.

![part11-5](images/part11/part11-5.png)

8. Sketch One side remain and Sketch to be Sketch003, and Copy Sketch002, and Pase to Sketch003.

![part11-6](images/part11/part11-6.png)

9. Change Sketch001 to be like this (Image), Notic Carborn Copy change follow by Sketch001. (But this Version 1.1.1 Carborn Copy has bug).

![part11-7](images/part11/part11-7.png)

## Part 12 - Loft & Pipe with Multiple Profiles

0. New Sketch with xy plane.
1. Draw Circle with R=50mm.
2. Select Datum Plane, In Z-direction=50mm.
3. At Datum Plane, Sketch, Draw Elipse From Center, 30mm, 0Degree, 15mm

![part12-1](images/part12/part12-1.png)

4. Select Sketch001, Select Datum Plane, In Z-direction=50mm, Around Y-axis=20Degree.

![part12-2](images/part12/part13-1.png)

5. At Last new Datum Plane, Sketch, Draw Rectangle with Rounded Corners W=25mm, H=20mm, R=5mm.

![part12-3](images/part12/part12-3.png)

6. Use Additive Loft, Follow by Images.

![part12-4](images/part12/part12-4.png)

![part12-5](images/part12/part12-5.png)

<br>

0. New Sketch with xy plane. 
1. Draw Circle with D=20mm.
2. New Sketch with xz plane.
3. Draw Polyline, Fillet, Dimension D=30, Dimension more, Equal (E).
4. Select Point and Line, Datum Plane,Attachment mode=Normal to edge.

![part12-6](images/part12/part12-6.png)

5. Select Datum Plane, Sketch, Rectangle with Rounded corners W=20mm, H=20mm, R=5mm.

![part12-7](images/part12/part12-7.png)

6. Select Sketch, Additive Pipe, Object, Select line.

![part12-8](images/part12/part12-8.png)

![part12-9](images/part12/part12-9.png)

7. Delete AdditivePipe, And Try more.
8. Select Point and Line, Datum Plane, Normal to edge, Attachment mode=Normal to edge.

![part12-10](images/part12/part12-10.png)

9. Select new Datum Plane, Draw Elips follow by image.

![part12-11](images/part12/part12-11.png)

10. Select Point and Line, Datum Plane, Normal to edge, Attachment mode=Normal to edge.
11. Select new Datum Plane, Draw Slot like image.

![part12-12](images/part12/part12-12.png)

12. Select Sketch, Additive Pipe, Object, Select line.

![part12-13](images/part12/part12-13.png)

![part12-14](images/part12/part12-14.png)

## 13 - Subtractive Loft & Pipe (Cut Shapes)