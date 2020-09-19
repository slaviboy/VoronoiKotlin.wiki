# VoronoiKotlin wiki page.  

Here you will find useful information about the VoronoiKoitlin library and how to use it in general. The library is used for generating voronoi diagram or delaunay triangulation and it implies useful methods for drawing the different elements on canvas or generating svg path data that can later be saved into [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) file. 


# Delaunay
Delaunay class is used when you want to generate the [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation), but since the algorithm for generating the Voronoi diagram is constructed by connecting the circumcenters of adjacent triangles in the Delaunay triangulation it is also needed when creating a Voronoi object.

<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/1.png" alt="Image" width="795px" height="auto" />

### Creating Delaunay object
To generate the Delaunay triangulation you first need to create Delaunay object and set your input point coordinates. You can set the coordinates as Float or Double values. Coordinates are set as Array, ArrayList or direct values, with two x,y coordinate values per point forming array in following format: [x1,y1,  x2,y2,  x3,y3,  x4,y4,  ...]. 

Below are examples of creating Delaunay objects using constructors or the available methods.

```kotlin

// as double values using the constructor
val delaunay1: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4 
)

// as DoubleArray
val delaunay2: Delaunay = Delaunay(
    *doubleArrayOf(
         110.0, 110.7,  // x1,y1
         233.0, 210.0,  // x2,y2
         320.0, 155.0,  // x3,y3
         277.0, 588.0   // x4,y4 
     )
)

// as float values that are converted to double values
val delaunay3: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4 
)

// as FloatArray that is converted to DoubleArray  
val delaunay4: Delaunay = Delaunay(
    *floatArrayOf(
         110.0, 110.7,  // x1,y1
         233.0, 210.0,  // x2,y2
         320.0, 155.0,  // x3,y3
         277.0, 588.0   // x4,y4 
     )
)

// as PointD objects
val delaunay5: Delaunay = Delaunay.from(
     PointD(110.0, 110.7), // x1,y1
     PointD(233.0, 210.0), // x2,y2
     PointD(320.0, 155.0), // x3,y3
     PointD(277.0, 588.0)  // x4,y4
)
```

### Generate Delaunay Triangulation

To get the triangles lines coordinates use the method **getLinesCoordinates()**, this method gets all line coordinates that include the hull and the half-edge lines. Since each line has two points and each point has two coordinate the values **x** and **y**, that gives total of four coordinate values per line. This means the returned array is in the format: [**x1,y1,x2,y2**,   x3,y3,x4,y4,   **x5,y5,x6,y6**,...].

To get the triangles coordinates use the method **getTrianglesCoordinates()**, this methods gets all triangle coordinates from the Delaunay triangulation. Since each triangle has three points and each point has two coordinate the values **x** and **y**, that gives total of six coordinate values per triangle. This means the returned array is in the format: [**x1,y1,x2,y2,x3,y3**,    x4,y4,x5,y5,x6,y6,    **x7,y7,x8,y8,x9,y9**, ...].

If you want to get the coordinates for each triangle separately use the sequence function **getTrianglesCoordinatesSequence()**, this methods gets all the coordinates for each triangle separately as ArrayList<Double>. The sequence can be converted to list using **toList()** method and used to retrieve all coordinate separately. This methods has one argument **isPathClosed** showing if triangles are considered as closed paths, which means that coordinate from the first point are added at the end of the array list. This is made intentionally for use in **lineTo** commands. Since each triangle has three points and each point has two coordinates (x and y), and the first point coordinates are added to the end of the arraylist, that gives total of eight coordinates per triangle for close path and six coordinates values per triangle for non-closed path.

To get the triangle center coordinates use the method **getTriangleCenterCoordinates()**, this method gets all the center point coordinates for each triangle of the Delaunay triangulation. Since each triangle has one center points and each point has two coordinate the values **x** and **y**, that gives total of two coordinate values per triangle. This means the returned array is in the format: [**x1,y1**,  x2,y2,  **x3,y3**, ...].

To get center point for particular triangle at given index use the method **getTriangleCenter()**, where the first argument is the index of the triangle. Triangle indices start at 0, here you must watch out for overflow error for element with index bigger or equal to the size of the array list.

To get only the coordinates for the hull from the Delauinay triangulation use the method **getHullCoordinates()**, this method has one argument which determines if path is closed or not. When path is closed coordinates from the first point are added at the end of the array list.

To get only the coordinates for particular triangle use the method **getTriangleCoordinates()**, this method has two indices first one shows the index of the triangle you would want to retrieve the coordinates. Second argument determines if path is closed or not. When path is closed coordinates from the first point are added at the end of the array list.

```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4 
)

// get all line coordinates for the Delaunay triangulation
val lineCoordinates: DoubleArray = delaunay.getLinesCoordinates()

// get all triangle coordinates for the Delaunay triangulation
val trianglesCoordinates: DoubleArray = delaunay.getTrianglesCoordinates()

// get coordinates for all triangles separately each as ArrayList<Double>
val trianglesCoordinatesSequence: List<ArrayList<Double>> = delaunay.getTrianglesCoordinatesSequence().toList()

// get all triangle center coordinates for the Delaunay triangulation
val trianglesCenterCoordinates: DoubleArray = delaunay.getTriangleCenterCoordinates()

// get first triangle center, since indices start at 0
val triangleCenter: Delaunator.PointD = delaunay.getTriangleCenter(0)

// get coordinates only for the hull
val hullCoordinates: ArrayList<Double> = delaunay.getHullCoordinates()
```

### Draw Delaunay Triangulation
 
To draw the delaunay triangulation into [android.graphics.Path](https://developer.android.com/reference/android/graphics/Path) that can later be drawn on to View canvas, use the **render** methods. These methods can receive any of the three object types: 
* **android.graphics.Path**
* **com.slaviboy.voronoi.Polygon**
* **com.slaviboy.voronoi.Path**

<br>
<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/5.png" alt="Image" width="614px" height="auto" />
 
To render all lines for the Delaunay triangulation use the methods **render()**, you can specify a existing path as first argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned. This is also true for all other render methods, they all can receive a path object as argument and return the path with all drawings. Reusing existing path, instead of creating new path each time requires less resources and is consider faster.

To render only the hull lines for the Delunay triangulation use the method **renderHull()** and to render only the half-edges lines use the method **renderHalfEdges()**. The method for rendering the hull has two arguments one for the path and second showing if path is closed or not. The method for rendering half-edges has only one argument for the path.

To render the input points as circles use the method **renderInputPoints()**, where you can specify the radius of the circles as first argument and the existing path as second argument.

To render a particular triangle at given index you can use the method **renderTriangle()**, where you specify the triangle index as first argument and the existing path as second arguments.

To render all triangle centers as circles use the method **renderCenters()**, where you specify the radius of the circle as first argument and the existing path as second argument.

```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4 
)

// render all lines for the Delaunay triangulation
val path1 = delaunay.render()

// use existing path and draw all lines for the Delaunay triangulation
val path = Path()
delaunay.render(path)

// render only the hull lines
val path2 = delaunay.renderHull()

// render only the half-edges lines
val path3 = delaunay.renderHalfEdges()

// render input points as circles, with default circle radius of 3.0 
val path4 = delaunay.renderInputPoints()

// render input points as circles with given radius
val path5 = delaunay.renderInputPoints(10.0)

// render the second triangle, since indices start from 0
val path6 = delaunay.renderTriangle(1)

// render all triangle center points with given radius
val path7 = delaunay.renderCenters(10.0)
```

### Update Delaunay Triangulation
To update the delaunay use the method **update()**, this method is used when you update the coordinates of the input points. That way there is no need to recreate new Delaunay object.

# Voronoi
Voronoi class is used when you want to generate the [Voronoi diagram](https://en.wikipedia.org/wiki/Voronoi_diagram#:~:text=In%20mathematics%2C%20a%20Voronoi%20diagram,%2C%20sites%2C%20or%20generators), but since the algorithm for generating thediagram is constructed by connecting the circumcenters of adjacent triangles in the Delaunay triangulation. That mean that Delaunay object it is also needed when constructing the Voronoi diagram. Fist argument of the constructor is the Delaunay object and the second argument is bound for limiting the voronoi diagram in the given boundary box, since lines for the Voronoi diagram are clipped to the bound

<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/2.png" alt="Image" width="795px" height="auto" />

### Creating Voronoi object
After creating the Delaunay object we set it as first argument of the constructor, if we want to specify bound for clipping the diagram we specify the second argument. If no second argument the default bound is used **RectD(0.0, 0.0, 960.0, 500.0)**. Another way of creating the voronoi object is to call the method **voronoi** from the delaunay object, where we an again specify the bound for the voronoi diagram.

```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4
)

// create voronoi object using constructor of the Voronoi class, using default bound
val voronoi1: Voronoi = Voronoi(delaunay)

// create voronoi using the method in the Delaunay class, using default bound
val voronoi2: Voronoi = delaunay.voronoi()

// create voronoi object using constructor of the Voronoi class, specify bound
val voronoi3: Voronoi = Voronoi(delaunay, RectD(0.0, 0.0, 500.0, 1000.0))

// create voronoi using the method in the Delaunay class, specify bound
val voronoi4: Voronoi = delaunay.voronoi(0.0, 0.0, 500.0, 1000.0)
```

### Generate Voronoi Diagram

To get all polygons(cells) coordinates of there points, as separate array list for each polygon use the method **getCellsCoordinates()**, this methods gets all coordinates for each cell separately. Each polygon coordinates are set as ArrayList<Double> and returned coordinate are the points pair, as each pair has the x and y coordinates for that particular point and is in format [ [x1,y1,  x2,y2, ...], [x1,y1,  x2,y2, ...], ... ]. This method has one argument that specify if the path is closed, that means the coordinates of the first point are added at the end of each corresponding array list.

If you want to get the coordinates for each polygon(cell) separately use the sequence function **getCellsCoordinatesSequence()**, this methods gets all the coordinates for each polygon separately as ArrayList<Double> and there coresponding index as **Voronoi.CellValues** object. The sequence can be converted to list using **toList()** method and used to retrieve all coordinate separately. This methods has one argument **isPathClosed** showing if triangles are considered as closed paths, which means that coordinate from the first point are added at the end of the array list. This method is similar to the method **getCellsCoordinates()**, but return object Voronoi.CellValues that holds not only the coordinates but also the index of the polygon.

To get all coordinates for the center points of each cell use the method **getCellsCenterCoordinates()**, this method gets all center coordinates for all polygons(cells). Returned coordinate are the points pair, as each pair has the x and y coordinates for that particular point and the returned array list is in format [x1,y1, **x2,y2**, x3,y3, **x4,y4**,...]. 
  
To get all line coordinates for the polygon(cells) use the method **getLinesCoordinates()**, this method gets all coordinates of each line that made all the polygons from the voronoi diagram. This method generates the coordinates as moveTo -> LineTo order, that means those are the coordinates of the two points for each line. Since each line has two points and each point has two coordinate the values **x** and **y**, that gives total of four coordinate values per line. This means the returned array is in the format: [**x1,y1,x2,y2**,   x3,y3,x4,y4,   **x5,y5,x6,y6**,...].

To get the coordinates for particular polygon(cell) use the methods **getCellCoordinates()**, this method return all coordinates of the points the makes the polygon at that particular index. This method accepts two arguments, the first one is the index of the polygon and the second one is the whether the path is close or not. When path is closed coordinates from the first point are added at the end of the array list.

```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4
)

// create voronoi object
val voronoi: Voronoi = Voronoi(delaunay)
 
// get all cells coordinates
val cellsCoordinates: ArrayList<ArrayList<Double>> = voronoi.getCellsCoordinates()

// get all cells coordinates as sequence and convert it to list
val cellsCoordinatesSequence: List<Voronoi.CellValues> = voronoi.getCellsCoordinatesSequence().toList()

// get all cells center coordinates
val cellsCenterCoordinates: ArrayList<Double> = voronoi.getCellsCenterCoordinates()

// get all line coordinates for all cells
val linesCoordinates: ArrayList<Double> = voronoi.getLinesCoordinates()

// get cell coordinates for particular cell given by index
val cellCoordinates: Voronoi.CellValues = voronoi.getCellCoordinates(2)
```

### Draw Voronoi Diagram
 
To draw the voronoi diagram into [android.graphics.Path](https://developer.android.com/reference/android/graphics/Path) that can later be drawn on to View canvas, use the **render** methods. These methods can receive any of the two available object types as argument: 
* **android.graphics.Path** 
* **com.slaviboy.voronoi.Path**

<br>
<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/7.png" alt="Image" width="666px" height="auto" />

To render all lines for the voronoi diagram use the methods **render()**, you can specify a existing path as first argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned. This is also true for all other render methods, they all can receive a path object as argument and return the path with all drawings. Reusing existing path, instead of creating new path each time requires less resources and is consider faster.

To render the bound of the voronoi diagram as rectangle use the method **renderBounds()**, you can specify a existing path as first argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned.

To render particular cell use the method **renderCell()**, first argument is the index of the polygon(cell) and you can specify a existing path as second argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned. Third argument is whether the path should be closed or not. This method is useful if you want to set the color for each polygon separately.

To render the input points use method **renderInputPoints()**, this method calls the original method from the Delaunay class. First argument is the radius of the circles for the input points and use second argument if you want to specify a existing path as second argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned.

To render the center points(centroid) of all polygons use the method **renderCenters()**. First argument is the radius of the circles for the input points and use second argument if you want to specify a existing path as second argument in case you want to reuse an existing path otherwise a new Path is automatically created and returned.


```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4
)

// create voronoi object
val voronoi: Voronoi = Voronoi(delaunay)
 
// render all lines for the voronoi diagram
val path1 = voronoi.render()

// use existing path and render all lines for the voronoi diagram
val path = Path()
voronoi.render(path)

// render voronoi diagram bound as rectangle
val path2 = voronoi.renderBounds()

// render particular cell using its index
val path3 = voronoi.renderCell(1)

// render the input points as circles with specified radius
val path4 = voronoi.renderInputPoints(10.0)

// render the center points for all polygons(cells) with specified radius
val path5 = voronoi.renderCenters(10.0)
```

### Lloyd Relaxation
The algorithm moves each input point towards the center of its coronoi polygon(cell), and repeats. You can learn more about the [Lloyd’s relaxation algorithm](https://en.wikipedia.org/wiki/Lloyd's_algorithm).

<br>
<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/3.png" alt="Image" width="666px" height="auto" />

To apply the Lloyd relaxation use the method **relax()**, where you specify the number of iteration of the algorithm.

```kotlin

// create delaunay object
val delaunay: Delaunay = Delaunay(
    110.0, 110.7,  // x1,y1
    233.0, 210.0,  // x2,y2
    320.0, 155.0,  // x3,y3
    277.0, 588.0   // x4,y4
)

// create voronoi object
val voronoi: Voronoi = Voronoi(delaunay)
 
// apply the Lloyd algorithm 50 times
voronoi.relax(50)

// render all lines of the voronoi diagram
val path = voronoi.render() 
```

# Path
Path class from the library which is located in **com.slaviboy.voronoi.Path**, is used to render delaunay or voronoi objects and represent them as [SVG path data](https://www.w3.org/TR/SVG/paths.html). That way you can save the delaunay traingulation or the voronoi diagram in to [SVG file](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). The class has multiple rendering methods that are used for representing different shapes like: circles, lines and rectangles. This is different from **android.graphics.Path**, which is native android class and is used to generate path that can be draw on canvas from your View.

Here are the available methods for representing drawing different shapes:
* **moveTo(x: Double, y: Double)** - move the points, used for generating lines before using the command lineTo
* **lineTo(x: Double, y: Double)** - generate line from previous point to current point
* **arc(x: Double, y: Double, r: Double)** - generate circle 
* **rect(x: Double, y: Double, w: Double, h: Double)** - generate rectangle
* **closePath()** - close the path

```kotlin

// create the path object
val path: Path = Path()

// move pointer for current point location
path.moveTo(100.0, 100.0)

// create line from previous point (100.0, 100.0), to current point (141.3, 199.2)
path.lineTo(141.3, 199.2)

// create line from previous point (141.3, 199.2), to current point (160.3, 166.6)
path.lineTo(160.3, 166.6)

// close the path forming a triangle
path.closePath()

// create rectangle
path.rect(100.0, 100.0, 400.0, 200.0)

// create circles
path.arc(100.0, 100.0, 20.0)
path.arc(500.0, 100.0, 20.0)
path.arc(100.0, 300.0, 40.0)
path.arc(500.0, 300.0, 10.0)

// get the path data
val pathData = path.getSVG(strokeColor = Color.BLUE, strokeWidth = 2.5)

```

<br>
<img src="https://github.com/slaviboy/VoronoiKotlin/blob/master/screens/8.png" alt="Image" width="666px" height="auto" />

# Polygon
Polygon class is used to represent polygon(cell) of the voronoi diagram and has useful methods that helps determine polygon properties such as center, area and perimetur of the polygon. The class is very similar to the Path class for generating lines using methods **moveTo()**, **lineTo()** and **closePath()**.

Below are given the available methods for determine of current polygon:
* **area()** - find area of current polygon
* **center()** - find center point(centroid) of current polygon
* **contains(x: Double, y: Double)** - find if point given by its x and y coordinates is inside current polygon
* **perimeter()** - find perimeter of current polygon (sum of the length for all sides)
* **bound()** - find the boundary box of current polygon 

```kotlin

// create the polygon object
val polygon = Polygon()

// move pointer for current point location
polygon.moveTo(0.0, 0.0)

// create line from previous point (0.0, 0.0), to current point (200.0, 0.0)
polygon.lineTo(200.0, 0.0)

// create line from previous point (200.0, 0.0), to current point (200.0, 200.0)
polygon.lineTo(200.0, 200.0)

// create line from previous point (200.0, 200.0), to current point (0.0, 200.0)
polygon.lineTo(0.0, 200.0)

// close path
polygon.closePath()


// find polygon area
val area: Double = polygon.area()

// find polygon perimeter
val perimeter: Double = polygon.perimeter()

// find polygon center
val center: PointD = polygon.center()

// check if point with coordinates (150.0, 150.0) is inside the polygon
val isPointInside = polygon.contains(150.0, 150.0)
```