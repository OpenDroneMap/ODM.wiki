There are the following run time parameters that can be used to adjust the results.

--To add a description of what each parameter does

    --match-size           Default Value "200"

    --resize-to            Default Value "1200"
    
    --start-with           Default Value "resize"
    --end-with             Default Value "odm_orthophoto"
    
    --cmvs-maxImages       Default Value 100
	
    --matcher-ratio        Default Value  0.6
    --matcher-threshold    Default Value  2.0
    
    --pmvs-level           Default Value  1
    --pmvs-csize           Default Value  2
    --pmvs-threshold       Default Value  0.7
    --pmvs-wsize           Default Value  7
    --pmvs-minImageNum     Default Value  3

    --odm_meshing-maxVertexCount  Default Value  100000

    --odm_meshing-octreeDepth     Default Value  9  :The higher the value for the octree-depth is chosen the more detailed results you will get. This is because the deeper the marching cubes algorithm goes the finer gets the granularity of the voxelgrid. On the other hand with noisy data you keep vertices in the generated mesh that are outliners but the algorithm doesn’t detect them as such. So a low value (between 5 and 7) provides a smoothing but you will lose detail. The higher the depth-value the higher is the resulting amount of vertices of the generated mesh but with more noise.

    --odm_meshing-samplesPerNode  Default Value  1  :specifies the minimum number of sample points that should fall within an octree node as the octree construction is adapted to sampling density. For noise-free data: [1.0, 5.0], noisy data: [15.0, 20.0]

    --odm_meshing-solverDivide    Default Value  9  : specifies depth at which a block Gauss-Seidel solver is used to solve Laplacian equation.

    --odm_texturing-textureResolution   Default Value  4096
    --odm_texturing-textureWithSize     Default Value  3600

    --odm_georeferencing-gcpFile	Default Value "gcp_list.txt"
    --odm_georeferencing-useGcp	        Default Value  "true"

Use the parameters in the following way

```./run.pl --odm_meshing-maxVertexCount 110000 --odm_meshing-octreeDepth 11   ``` ...etc