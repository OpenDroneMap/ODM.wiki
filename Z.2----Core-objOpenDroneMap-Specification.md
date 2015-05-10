class Open Drone Map

 parseArgs();
 prepareObjects();

 chdir($jobOptions{jobDir});

 switch ($args{"--start-with"}) {

  case "resize" { resize(); }

  case "getKeypoints" { getKeypoints(); }

  case "match" { match(); }

  case "bundler" { bundler(); }

  case "cmvs" { cmvs(); }

  case "pmvs" { pmvs(); }

  case "odm_meshing" { odm_meshing(); }

  case "odm_texturing" { odm_texturing(); }

   case "odm_georeferencing" { odm_georeferencing(); }

66 | case "odm_orthophoto" { odm_orthophoto(); }

67 | }