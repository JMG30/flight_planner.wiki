# Guide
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