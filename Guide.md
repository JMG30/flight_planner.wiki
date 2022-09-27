# Guide

## Interface Description

![interface_4_transparent](https://user-images.githubusercontent.com/44444960/187961308-a49e4d43-ccba-4100-9ace-6312d201c278.png)

1. Select camera or set parameters – list of available cameras. After selecting one of them, camera parameters [2, 3, 4, 5] on the right will be filled in,
2. Focal Length – distance between the lens and the image sensor when the subject is in focus,
3. Sensor Pixel Size – called sometimes pixel pitch. It is a distanse from the centre of a pixel to the centre of the adjacent pixel,
4. Image Height – number of pixels along track of flight,
5. Image Width – number of pixels across track of flight,
6. Save Camera – allows the user to save camera parameters that are currently displayed on the right [2, 3, 4, 5]. User needs to enter camera’s name,
7. Delete Camera – allows the user to delete camera from the cameras list [1],
8. DTM – place to input Digital Terrain Model in raster format. This layer is required if user wants to design flight in _Separate Altitude ASL For Each Strip_ [14] or _Terrain Following_ [15]  mode or to get heights to fulfill _Terrain Minimum Height_ [16a] and _Terrain Maximum Height_ [16b] that are used in _One Altitude ASL For Entire Flight_ [13] mode. This layer is also required if user wants to get outputs of _Quality Control_ [24] panel. DTM can be dowloaded e.g. via SRTM Downloader plugin,
9. Flight Design – panel where user can set all the parameters necessary to plan the flight,
10. Block – panel that allows to plan block type flight ,
* 10a. Area of Interest (AoI) – polygon vector layer representing the area over which user wants to fly. This layer must be in metric CRS,
* 10b. Flight direction – angle that indicate the direction of strips, set with the dial or spinbox,
11. Corridor – panel that allows user to plan corridor type flight,
* 11a. Corridor Line – line vector layer that indicates the main axes of a linear object (e.g. river, road, railroad) that user wants to photograph. This layer must be in metric CRS,
* 11b. Buffer size – an invisible Area of Interest with a width of 2 Buffer size will be created around each main axis of the _Corridor Line_ [11a]. This indirectly determines the number of strips for the axis,

![obraz](https://user-images.githubusercontent.com/44444960/188069617-bf1188de-a018-4b83-9078-bba374b26a54.png)

12. Altitude Type – user can design flight altitude selecting by one of the three modes:
13. One Altitude ASL For Entire Flight – this mode sets one constant flight altitude, that based on the average height of the terrain calculated from _Terrain Minimum Height_ [16a] and _Terrain Maximum Height_ [16b] with added flight altitude derived from _GSD_ [17], _Focal Length_ [2] and _Sensor Pixel Size_ [3]. Only in this mode _DTM_ [8] is not required and user can set _Minimum_ [16a] and _Maximum_ [16b] _Terrains Heights_ by itself,
14. Separate Altitude For Each Strip – design for each strip one constant flight altitude that is based on minimum and maximum terrain heights within each strip derived from _DTM_ [8] which is required. This mode **DOES NOT** use heights from [16a] and [16b],
15. Terrain Following – allows the aircraft to follow the altitude of the terrain with a specified tolerance [23]. Only in this mode user can directly indicate constant flight _Altitude Above Ground Level_ [18]. _DTM_ [8] is required.
16. More settings – give possibility to set _Terrain Heights_ [16a, 16b] for _One Altitude ASL For Entire Flight_ [13] mode if user for some reason did not load _DTM_ [8],
* 16a. Terrain Minimum Height – minimum height of the terrain within _AoI_ [10a], that user can fulfill by itself if there is no access to _DTM_ [8]
* 16b. Terrain Maximum Height - maximum height of the terrain within _AoI_ [10a], that user can fulfill by itself if there is no access to _DTM_ [8]
* 16c. Get Heights from DTM – however if _DTM_ [8] is loaded user can automatically get _Minimum_ [16a] and _Maximum_ [16b] _Terrain Heights_ that are always used to calculate average height of terrain, but **only** for _One Altitude ASL For Entire Flight_ [13] mode.
* 16d. Increase front/side overlap – based on _GSD_ [17], _Focal Length_ [2], _Sensor Pixel Size_ [3] and _Minimum_ [16a] and _Maximum_ [16b] _Terrain Heights_ allows user to increase _Front Overlap_ [19] and _Side Overlap_ [20]. The greater the difference between the _Minimum_ [16a] and _Maximum_ [16b] _Heights_, the greater the increase in Overlaps [19, 20] will be. This feature is designed to help the user in determining sufficient photo coverage,
17. GSD – Ground Sampling Distance is the distance between two consecutive pixel centers measured on the ground. Based on this value and the _Focal Length_ [2] and _Sensor Pixel Size_ [3], the _Altitude Above Ground Level_ [18] is calculated,
18. Alt. Above Ground Level – Altitude AGL is derived from values of _GSD_ [17], _Focal Length_ [2] and _Sensor Pixel Size_ [3]. This value can be fulfill by the user only in _Terrain Following_ [15] mode, because other two methods are aiming on maintain constant altitude above sea level, not the ground level,
19. Front Overlap – overlap between two adjacent photos in a strip,
20. Side Overlap – overlap between two adjacent strips,
21. Multiple of Base Exceed AoI – is the number that specifies the multiple of the longitudinal base (distance between two adjacent centre projections in strip) within which the projection centers will be designed. The Multiple is calcuated from the boundary of the _Area of Interest_ [10a] in outward direction. The image below shows an example for a Multiple of 2:

![multiple_base](https://user-images.githubusercontent.com/44444960/187781226-f3743596-9edb-43d2-9356-f513381fb710.png)

Light-green projection centers lie further than the length of the two bases, so they were not included in the final design.

22. First and Last Strip Exceed AoI - determines how much of the image (from the first and last strip) will go beyond the _Area of Interest_ [10a]. The following example shows what setting this parameter to 30% means:

![first_last_strip](https://user-images.githubusercontent.com/44444960/187781245-2510681c-ae5a-4337-8be4-6bac9fa9ebdf.png)

23. Terrain Following’s Tolerance – parameter that determines how accurately the aircraft will follow the altitude of the terrain. The lower the tolerance, the more accurate the terrain following will be, resulting in more projected waypoints and more changes in the flight trajectory,
24. Quality Control – panel that the user can treat as post-processing. Requires _DTM_ [8] layer and _Projection Centers_ [25] with Exterior Orientation parameters in the attribute table. Allows checking the geometric aspect of the designed (or already made) photogrammetric flight,
25. Projection Centres Layer – is a point layer (must be metric CRS), that must contain attribute table with Exterior Orientation parameters for each photo,
26. Altitude Above Sea Level – after indicating the layer of _Projection Centers_ [25], user can choose whether to specify the relative altitude [27] of the projection centers or their absolute altitude,
27. Altitude Above Ground Level – if the user cannot specify the _Altitude Above Sea Level_ [26] of the _Projection Centers_ [25] there is an option to indicate their relative altitude,
28. Omega – an angle that describes rotation of photo around X axis,
29. Phi - an angle that describes rotation of photo around Y axis,
30. Kappa - an angle that describes rotation of photo around Z axis,

![opk](https://user-images.githubusercontent.com/44444960/187931478-c7ebda73-89f7-489b-b77b-6b41a1b6bc26.PNG)

It should be noted that Omega, Phi, Kappa are not the same as Yaw, Pitch, Roll angles.

31. Photo Footprint – checkbox that allows user to get polygon vector layer representing real ground range of each photo,
32. Iteration Threshold – _Photo Footprint_ [31] is calculated in an iterative manner. The calculation is terminated when the distance between the vertex of the photo footprint from the i-th iteration and the previous step is less than the assumed Threshold. The smaller the Threshold, the longer the calculation takes and the more accurately the _Photo Footprint_ [31] is,
33. Number of Overlapping Images - raster form of _Photo Footprint_ [31], which makes it much easier to check the number of photo coverage. The resolution of the layer is the same as that of the _DTM_ [8],
34. GSD map - is a raster layer showing the actual ground sampling distance (it gives correct results also for oblique images). The resolution of the layer is the same as that of the _DTM_ [8].


***


## Example of flight design and quality control, step by step

### Flight Design

1. Set the camera parameters, for example as below

![obraz](https://user-images.githubusercontent.com/44444960/187990929-8a662319-1703-4c3a-9694-fb7d964ae7bc.png)

2. Load DTM that cover entire Area of Interest

![obraz](https://user-images.githubusercontent.com/44444960/187991080-b98a6549-080b-4d4a-ae79-121e852ba5b1.png)

3. Load Area of Interest and set Flight Direction, which should follow the longer dimension of the AoI - the smaller number of strips, the better

![obraz](https://user-images.githubusercontent.com/44444960/187997552-3dafe3b0-3b87-40ac-a2f9-94ebe8e9e9a0.png)

4. Choose Altitude Type and Tolerance if you selected Terrain Following mode. If you have chosen One Altitude For Entire Flight mode you can use More settings panel and get Minimum and Maximum Heights from DTM (then check Increase front/side overlap if you want)

![obraz](https://user-images.githubusercontent.com/44444960/187999518-3dc752ff-171a-4784-830e-d7c60984ef1c.png)

5. Set GSD you want to get (or Altitude AGL if Terrain Following mode has been chosen), determine Front Overlap, Side Overlap, Multiple of Base that will exceed AoI and the percentage of images that exceed the Frist and Last Strip

![obraz](https://user-images.githubusercontent.com/44444960/187998717-052dc14d-b3f2-4aa6-8e14-b63c25ebd305.png)

6. Click Run and take a look at output layers:

* projection centres
* flight line
* waypoints
* photos

![obraz](https://user-images.githubusercontent.com/44444960/187999806-5472bfcb-2f7e-4184-9e71-bb9ce453e2d3.png)

Fragment of attribute table of projection centres layer:

![obraz](https://user-images.githubusercontent.com/44444960/188000367-1a125565-5ff9-4949-a8e6-2afe241607d0.png)

Fragment of attribute table of waypoints layer:

![obraz](https://user-images.githubusercontent.com/44444960/188002273-d7d20e22-b20b-41e2-bc5f-965b7243e3d7.png)

A 3d preview of the designed flight is possible in the Qgis2threejs plugin. White spheres present waypoints, colorful spheres present projections centres for each strip:

![obraz](https://user-images.githubusercontent.com/44444960/188001681-7b22425f-ab9e-4f07-b629-733baec5239e.png)


#### **Litchi**
For Litchi users [@pdfinn](https://github.com/pdfinn) has created a tool that can help convert the plugin outputs to Litchi mission: https://github.com/pdfinn/flightplan2litchimission


### Quality Control

Once the flight is designed, you can do post-processing and see how well the images will cover the terrain and what is the real GSD.

1. Check if the camera parameters are the same as when you designed the flight, load the DTM

![obraz](https://user-images.githubusercontent.com/44444960/188003344-83d8b59b-6ba2-4859-8452-05bd0cff8f18.png)

2. load a layer of projection centers from the designed flight

![obraz](https://user-images.githubusercontent.com/44444960/188003537-6b56fa33-7765-4be4-b9be-a22faa326880.png)

3. Select Altitude Above Sea Level or Above Ground Level and point appropriate field from table attribute

![obraz](https://user-images.githubusercontent.com/44444960/188003584-7ff89a4a-e565-427c-a39a-ce25b9803846.png)

4. Select Kappa, Omega and Phi fields from attribute table 

![obraz](https://user-images.githubusercontent.com/44444960/188003661-050041a9-646e-4d40-a14a-267c6143b468.png)

5. Choose what you want to check - you can mark all three checkboxes or just one. Don't forget to set Iteration Threshold.

![obraz](https://user-images.githubusercontent.com/44444960/188003819-dcff3182-9441-4272-8a07-e823970bd636.png)

6. Click Run and take a look at the result layers:

![obraz](https://user-images.githubusercontent.com/44444960/188004666-2e1ed9d9-4e68-4049-b830-02b0e568bc5e.png)

Photo Footprint:

![obraz](https://user-images.githubusercontent.com/44444960/188004823-2e3807d3-0c83-4d44-87a8-c6228fa9b81c.png)

Less accurate than Footprint, but easier to check land coverage Number of Overlapping Images layer:

![obraz](https://user-images.githubusercontent.com/44444960/188004958-44b93f18-ea22-49e8-83fa-030aa269b4c2.png)
![obraz](https://user-images.githubusercontent.com/44444960/188005595-73f23fb4-1599-45cd-9ed7-4fe0193edb56.png)

GSD map:

![obraz](https://user-images.githubusercontent.com/44444960/188005145-acb14c1c-9354-4b4a-b842-8e6654991fd1.png)
![obraz](https://user-images.githubusercontent.com/44444960/188005418-ca4f1eea-1573-44df-bbed-1d309edbfee6.png)

--------------------------------------------------------------
# Old Guide (Flight Planner version 0.5.4 or earlier)
![interfejs](https://user-images.githubusercontent.com/44444960/87466556-c383db00-c616-11ea-91c2-1b9bbc2ea07a.png)

### Flight planning

* **Block** tab allows to make a flight plan of block type. You need to:
  * provide polygon **Area of Interest** (*.shp and metric CRS)
  * set **Flight direction** of strips
* **Corridor** tab allows to make a flight plan of corridor type. You need to:
  * provide **Corridor line** layer showing main axes of flight (*.shp and metric CRS)
  * set the **Buffer size** of the flight axes, which indirectly determines the number of strips within the axis
* In the upper right side you can choose one of camera from cameras library or type your own parameters:
  * **Focal length**
  * **Sensor pixel size**
  * Number of pixels **along** and **across track**
* You can save your own camera parameters by **Add camera** button (necessary saving as .txt in default directory)
* To remove camera from cameras library, just choose the one and click **Delete camera**
* Below camera section set desirable **GSD** (Ground Sampling Distance)
* Specify **overlap** between consecutive photos and **sidelap** between consecutive strips
* **Increase due to landform** is the hint as to how much to increase overlap and sidelap due to the differences between the maximum height and minimum height of the terrain
* **Maximum** and **minimum** terrain heights in the Area of Interest are the values that affect the calculation of the flight altitude and increasing the overlap/sidelap values.
* If you load raster **DTM**, the **Get from DTM** button will become active - it allows you to get minimum and maximum terrain heights automatically.
* **One altitude** for the whole project is always available. After loading DTM two more options of planning altitude flight height will become active:
  * **Altitude for each strip**
  * **Terrain following**
* At the end you can specify two margins of exceeding photos beyond the Area of Interest:
  * **exceeding AoI by multiple of base** is the number that specifies the multiple of the longitudinal base (outside the Area of Interest) within which the projection centers will be designed
  * **exceeding AoI by the first and last strip** specifies how big part of the photo (of the first and last strips) will extend out of the area of interest
* **Accept** button runs calculations. If you choose an option _one altitude_, flight plan will be design very fast. If you choose _altitude for each strip_ or _terrain following_ it takes much more time

### Flight control

* **Projection centers layer** is a point shapefile layer (metric CRS), that must contain attribute table with Exterior Orientation parameters for each photo:
   * **Alt. ASL** is altitude above sea level (fields must be numeric type)
   * three angles: **Omega**, **Phi** and **Kappa** (fields must be numeric type)
* **Photo footprint** allows you to get a vector layer showing the real photos coverage. The coordinates of the layer's vertices are iteratively calculated, so after checking this option you can also specify the **iteration threshold**. The threshold specifies the maximum allowable distance between the vertices of the previous and current iteration - the smaller the threshold value, the longer the calculations will take, but the result will be more reliable.
* **Logical sum of overlapping images** is a raster form of the _Photo footprint_, but it makes it much easier to check how many photos a given place covers. The resolution of result layer is the same as DTM's resolution.
* **GSD map** is a raster layer showing the real Ground Sampling Distance (it gives a correct results also for oblique images). The resolution of result layer is the same as DTM's resolution.

For all type of Flight Controls you need DTM and specify camera parameters. 
Cutting the DTM to the smallest possible size (but still covering the expected area of results) **significantly** reduces the calculation time.

For some type of errors _Error_log.txt_ file in the plugin's directory is created. Sending it to me will be very helpful.