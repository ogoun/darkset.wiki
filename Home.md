Darkset project - App with utilities for most of the most common operations on images datasets.

* Merge datasets
* View dataset
* Create new dataset
* Augmentations

## Dataset format.

The following format has been adopted (taken from project https://github.com/AlexeyAB/darknet).
* **%RootFolder%** - dataset root folder.
* **%RootFolder%**/obj - folder with images and labels
* **%RootFolder%**/obj.data - dataset description file
* **%RootFolder%**/obj.names - classes names file
* **%RootFolder%**/train.txt - images files for train
* **%RootFolder%**/test.txt - images files for test

## Annotations file format
Annotation files are stored in the same directory as the images, and contain records about the bounding boxes in the form:

class_number cx cy width height

,where

* class_number - class sequence number
* cx - center of the bounding box on the OX axis, in relative metric [0, 1]
* cy - center of the bounding box on the OY axis, in relative metric [0, 1]
* width - bounding box width, in relative metric [0, 1]
* height - bounding box height, in relative metric [0, 1]

**ATTENTION** numbers in float format with a dot as a separator of the integer and fractional part.

## An example annotation file for a single image

```
0 0.593879 0.3954744 0.01111151 0.01875067
0 0.6038992 0.3666043 0.00932573 0.01696489
0 0.6567781 0.2807381 0.007539952 0.016072
```

To convert to real coordinates on an image of size W x H:

```
box_left = (cx - width / 2.0f) * W
box_top = (cy - height / 2.0f) * H
box_width = width * W
box_height = height * H
```
## Example class names file _obj.names_
```
aeroplane
bicycle
bird
boat
bottle
bus
car
cat
```
Indexing classes starts at zero. If you look at the annotations in the example above, it turns out that all three objects in the image belong to airplanes.

## Sample dataset description file _obj.data_
```
classes= 8
train= D:\darknet\data\train.txt
valid= D:\darknet\data\test.txt
names= D:\darknet\data\obj.names
backup= D:\darknet\backup\
```

The application records absolute paths.

## Sample files _train.txt_ and _test.txt_
```
D:\darknet\data\obj\24373.jpg
D:\darknet\data\obj\24544.jpg
D:\darknet\data\obj\24609.jpg
D:\darknet\data\obj\25615.jpg
D:\darknet\data\obj\25847.jpg
D:\darknet\data\obj\26021.jpg
D:\darknet\data\obj\26240.jpg
D:\darknet\data\obj\26839.jpg
D:\darknet\data\obj\27105.jpg
D:\darknet\data\obj\27688.jpg
D:\darknet\data\obj\27946.jpg
D:\darknet\data\obj\27950.jpg
D:\darknet\data\obj\28256.jpg
D:\darknet\data\obj\28278.jpg
```

File paths are absolute.