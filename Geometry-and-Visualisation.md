Text taken from: 

[Udacity](https://classroom.udacity.com/nanodegrees/nd001/parts/c3e7b0d6-ffef-4421-b5fc-6df10fd0a1ae/modules/a2527452-bb9f-431c-bfa7-a20b17992650/lessons/8304370457/concepts/3632a49f-9ce4-45aa-bb1d-859ee9fb1df4)

## Geometry

The geometry library can be loaded by specifying “libraries=geometry” when loading the JavaScript API in your site. This library does not contain any classes, but rather, contains methods within three namespaces:

**spherical** contains spherical geometry utilities in order to allow you to compute angles, distances, headings, and areas in a spherical plane. Some examples of this are computeArea, which takes in a polygon path (as a set of lat/lng pairs) and gets the area, or computeDistanceBetween, which takes in two lat/lng points and calculates the distance between them on the earth, taking into account the earth’s curvature.
**poly** contains utility functions for computations involving polygons and polylines, to allow you determine if a point is within a polygon, or if a point lies within a specified distance of a polyline.
**encoding** contains utilities for encoding and decoding polyline paths according to the Encoded Polyline Algorithm.

## Visualization
The visualization library can be loaded by specifying “libraries=visualizations” when loading the JavaScript API in your site. This library contains one class, the “HeatmapLayer” class, which allows you to visualize data intensity at a given geographical point. A few pointers:

- You’ll usually have a dataset to visualize when using this class - you can store the data client-side, but it may reduce the performance of your site if the dataset is large
- You can also store the data server side and access it dynamically, but you will sacrifice some client side data manipulation options
