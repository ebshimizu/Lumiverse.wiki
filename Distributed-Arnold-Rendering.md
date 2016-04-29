# Overview
Lumiverse now supports making distributed Arnold rendering calls to remote servers. If you want to render an image with a lot of anti-aliasing samples and have a beefy machine that would do the job much faster than your workstation, you can configure your rig file to use the remote machine to render the images from your ArnoldPatch.

# Requirements
- node >= v5.9.1 (seems to actually be necessary for node-gyp to successfully build).
- node-gyp >= v3.3.1
- python 2.7.* (python >= 3 will not work)
- An arnold SDK
- Lumiverse

# Configuring dumiverse
In order to use distributed rendering, you should first set up your remote rendering server. To do so, navigate to the Lumiverse repository and open the Dumiverse folder in `source/LumiverseCore/Simulation/Dumiverse`. In there you'll see the following files:

## package.json
This is a JSON file containing information about dumiverse and its dependencies. Run `npm build` in the directory containing package.json to install the npm dependencies that dumiverse requires. If for some reason not all of the dependencies are installed automatically just install whichever ones you need with `npm install <dependency>`.

## node_make.py
This is a python script that you can run to set up and build the module that will make native library calls to the Arnold renderer. To use it, execute the following command:
    
    python node_make.py -i <semicolon_delimited_include_paths_list> -l <semicolon_delimited_libs>

### parameters
1. The first parameter is a semicolon delimited list of include paths. This should paths to all include files that that need to be used when building the application. Theoretically this should just be libjson and Lumiverse. Here is an example: `M_INCLUDE_PATH=/usr3/dcv/arnold/include;/usr3/dcv/lumiverse_install/include`

2. The second parameter is a semicolon delimited list of libraries that need to be linked into the module. This includes arnold shared libraries, LumiverseCore, libjson, LumiverseCoreShared, clp, and whatever else is needed. Example: `M_LIBS=/usr3/dcv/MtoA/bin/libai.so;/usr3/dcv/lumiverse_install/Release/lib/libLumiverseCore.a;/usr3/dcv/lumiverse_install/Release/lib/libLumiverse    ShowControl.a;/usr3/dcv/lumiverse_install/Release/lib/liblibjson.a;/usr3/dcv/lumiverse_install/Release/lib/libclp.a`


node_make.py will use the include path and library path you gave it to output a `binding.gyp` file that node uses to determine how to build the dumiverse module. If for some reason you intend to be calling `python node_make.py` more than once, you can set environment variables `M_INCLUDE_PATHS` and `M_LIBS` to avoid having to pass the same parameters every time you build the project.

*IMPORTANT NOTE:* As of 4/13/2016, this script does not work on windows. Apparently windows can't find the node-gyp executable if you execute `call(["node-gyp", "clean"])` in Python. In addition, for some reason Windows has trouble resolving some symbols in the linking phase when the module is being built. This server has only been tested in a Unix environment anyways, so you're probably safer just staying in Unix land for now. It would be very good to get this fixed for testing purposes though.

## binding_make.gyp
This is a skeleton file that is used by node_make.py to output a `binding.gyp` file. This file is the input / configuration file for node-gyp (the tool for building node modules), and the output binding.gyp file contains paths to the include dir and ai library file that you specified on the command line when calling `python node_make.py`. Hopefully you can completely ignore this file.

## Dumiverse.cpp, Dumiverse.h
These are the actual C++ files that contain the logic of our node module. Nothing more to say here, really.

## Dumiverse.i
This file is consumed by swig to create a file that is used by node-gyp when building our module. It basically outputs a C++ file with all of the necessary V8 logic to register our functions in the node module. Swig is called from node_make.py, and outputs a file called `Dumiverse_wrap.cxx` that is given as one of the source files in binding.gyp.

## dumiverse.js
Finally, this is the node web server code. It contains the code for listening to API endpoints, and making native calls to C++ libraries for rendering. Now that you're done building the dumiverse node module, you can start up the web server by executing the command:
    node dumiverse <port>
where `port` is the port number that the server will listen on for requests. Here is an example call:

    node dumiverse.js 3000

## Textures and other resources
The .ass file you want to render is being rendered on the remote server. Therefore, any textures or other files listed in the .ass file have to provide the full path to the file on the *remote rendering side*. For example:

```
MayaFile
{
 name file1
 coverage 1 1
 translateFrame 0 0
 rotateFrame 0
 filename "/path/on/remote/server/textures/floor_black_tile.jpg"
 // ...
}
```
## Plugins
There's some weird issue where plugins aren't being loaded on the first set of calls to the renderer (i.e. the first run through of a test). If you keep the renderer running it should be fine on future requests. Need to figure out what's going on here (obviously). In any case, in your rig JSON where you define the patch that uses distributed rendering, the pluginDir should list the plugins on the remote renderer (the remote renderer will load the plugins listed there when it initializes arnold).


# Using in Lumiverse
To use the distributed Arnold renderer in Lumiverse, we need to specify that we want to use a distributed renderer in our rig. Here is an example of a rig file that uses the distributed renderer:
```
{
	"version" : "2.2",
	"refreshRate" : 40,
	"devices" : {
            // devices here
	},
	"patches" : {
		"arnold" : {
			"type" : "ArnoldAnimationPatch",
			"sceneFile" : "C:/Users/Dcver_000/Desktop/CMU/Classes/s2016/independent_study/Test/LumiverseTest/LumiverseTest/test_dist.ass",
			"predictive" : 0,
			"gamma" : 2.2,
			"lights" : {},
            "arnoldParamMaps": { },
            "distributed": {
              "host": "muir.graphics.cs.cmu.edu",
              "port": 3000,
              "outputPath":  "/usr3/dcv/test.exr"
            }
		}
	}
}
```
Notice the distributed block in the "arnold" block. As you can see, `host` specifies the hostname of the remote renderer, `port` specifies the port number that the remote renderer is listening on, and `outputPath` is an *optional* parameter that tells the remote renderer where it should look to clean up any output files that arnold creates from the ass file (can I remove this on the remote renderer side?). If you leave it out, the remote renderer will still work.

Other than this, the interface that the remote renderer extends should be identical to that of whatever you use locally for an `ArnoldAnimationPatch`. While we're on that subject, the remote renderer is only guaranteed to work for the ArnoldAnimationPatch, though theoretically it should work for any patch that extends `ArnoldPatch` as long as you make the right calls to `init(this->toJSON())`, `render(devices)`, etc to give the interface the information it needs. Here is an example test script that runs correctly:

```
#include <LumiverseCore.h>
#include <iostream>
#include <chrono>
#include <thread>

using namespace Lumiverse;
using namespace std;

int main()
{
	string pathToRig = "./testDistributedRender.rig.json"; // contains distributed json entries
	Rig rig(pathToRig);

	ArnoldAnimationPatch *patch = (ArnoldAnimationPatch *)rig.getPatch("arnold");
	const set<Device *> devices = rig.getDeviceRaw();
	rig.run();

	patch->renderSingleFrame(devices, ".", "output");

	// Add a parameter to the device. Parameters are controlled over the network.
	for (auto i = devices.begin(); i != devices.end(); i++) {
		LumiverseFloat *intensity = new LumiverseFloat((*i)->getFloat("intensity"));
		*intensity += 500.f;
		(*i)->setParam("intensity", (LumiverseType*) intensity);
	}
	patch->getArnoldInterface()->setOptionParameter("AA_samples", 3);

	patch->renderSingleFrame(devices, ".", "output_brighter");


	patch->getArnoldInterface()->setOptionParameter("width", 980);
	patch->getArnoldInterface()->setOptionParameter("height", 700);
	patch->renderSingleFrame(devices, ".", "output_diff_dimens");
	return 0;
}
```

## Caching / Relighting
Lumiverse also supports relighting for Arnold rendering. To use it, all you need to do is include the following JSON entry in your rig's patch definition:
```
"cache_rendering":  true
```
At that point, Lumiverse should automatically switch to using relighting. Note that the first time you render a device will likely be pretty slow because Lumiverse has to create a basis image for each lighting device at the maximum image dimensions (1920 x 980) with a full light spectrum.

### Making the cache stale
For a given lighting device in Lumiverse, if you rotate the device, change its position, change its penumbra angle, or change its distance, it will cause the device's cached copy to be stale. Lumiverse should automatically re-render and refill the updated device in the cache next time you call render.

In addition, if you ever change the sampling rate it causes the entire cache to become stale. For this reason, it is recommended that you choose a high sample rate when you first fill the cache.

### Using with distributed renderer
To use caching with the distributed renderer, all you need to do is include JSON entries for both a distributed renderer and the cache JSON entry mentioned above, i.e.:
```
"distributed": {
    "host": "muir.graphics.cs.cmu.edu",
    "port": 4000
},
"cache_rendering":  true
```