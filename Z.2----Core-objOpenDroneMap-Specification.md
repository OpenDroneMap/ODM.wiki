`class ODMImage():`

`    def __init__(self,path):`

`    return odmImage`

`class ODMParameterSet():`

`    def __init__(self, pathToInputParamFile):`

`    --XML format?--`

`    return objParameters`    


`class OpenDroneMap():`

`    def __init__(self, objModel, objParameters, dictImages)`

`    parseArgs();`

`    prepareObjects();`

`    chdir($jobOptions{jobDir});`

`    switch ($args{"--start-with"}) {`

`    case "resize" { resize(); }`

`    case "getKeypoints" { getKeypoints(); }`

`    case "match" { match(); }`

`    case "bundler" { bundler(); }`

`    case "cmvs" { cmvs(); }`

`    case "pmvs" { pmvs(); }`

`    case "odm_meshing" { odm_meshing(); }`

`   case "odm_texturing" { odm_texturing(); }`

`    case "odm_georeferencing" { odm_georeferencing(); }`

`    case "odm_orthophoto" { odm_orthophoto(); }`

``