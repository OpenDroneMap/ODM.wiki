`class ODMImage():`

`
***
def __init__(self,path):`

`    return odmImage`

`class ODMParameterSet():`

`    def __init__(self, pathToInputParamFile):`

`    --XML format?--`

`    return objParameters`    


`class OpenDroneMap():`

`    def __init__(self, objModel, objParameters, dictImages)`

`         parseArgs();`

`         prepareObjects();`

`     chdir($jobOptions{jobDir});`

`     ($args{"--start-with"}) {`

`     "resize" { resize(); }`

`     "getKeypoints" { getKeypoints(); }`

`     "match" { match(); }`

`     "bundler" { bundler(); }`

`     "cmvs" { cmvs(); }`

`     "pmvs" { pmvs(); }`

`     "odm_meshing" { odm_meshing(); }`

`     "odm_texturing" { odm_texturing(); }`

`     "odm_georeferencing" { odm_georeferencing(); }`

`     "odm_orthophoto" { odm_orthophoto(); }`

``