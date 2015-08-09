The output from Open Drone Map produces 2 folders

```reconstruction-with-image-size-2400```  -- This is the folder that OpenDroneMap used to generate the data, the resized images etc

```reconstruction-with-image-size-2400-results```  -- this folder contains the point cloud and the fully textured meshes.

You can access the full textured meshes using MeshLab. Open MeshLab, and choose File:Import Mesh and choose your textured mesh from a location similar to the following: `reconstruction-with-image-size-1200-results\odm_texturing\odm_textured_model.obj`