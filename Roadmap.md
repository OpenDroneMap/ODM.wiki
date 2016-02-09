## Short Term Improvements:

### Merge existing and proposed changes into the [cmake fork](https://github.com/edgarriba/OpenDroneMap/tree/cmake)
* add any OO improvements from other work
* update argparse arguments
* add pythonized ccd_defs_check.py
* update Dockerfile
* fix GCP reading order
* add GDAL specifications for GCP lists
* add XYZ poind cloud output
* use mkdir_p() everywhere
* optimize prepare_objects
* improve logging and messages
* other clerical changes (README, etc)
* optimize slow code (i.e. PMVS)

### Push cmake fork to gh-pages
* implement testing protocol
* update licenses
* release odm v0.1

### Texturing/blending (contracted)
* Add image blending and exposure adjustments
* Improve image stitching

### Video/SLAM reconstruction (contracted)
* ORB vs. LSD SLAM approaches

## Long Term Improvements:

### Processing pipeline improvements:

* Semi-global matching for denser point clouds
* Replacement of lastools with PDAL

### Processing pipeline augmentation:

* Point cloud partitioning / classification
* Improvement of meshing (treat buildings differently than vegetation than ground, etc.)
* DEM generation

### Web improvements

* Development of Python API
* Development of web front end(s)