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
    --odm_meshing-octreeDepth     Default Value  9
    --odm_meshing-samplesPerNode  Default Value  1
    --odm_meshing-solverDivide    Default Value  9

    --odm_texturing-textureResolution   Default Value  4096
    --odm_texturing-textureWithSize     Default Value  3600

    --odm_georeferencing-gcpFile	Default Value "gcp_list.txt"
    --odm_georeferencing-useGcp	        Default Value  "true"

Use the parameters in the following way

```./run.pl --odm_meshing-maxVertexCount 110000 --odm_meshing-octreeDepth 11   ``` ...etc