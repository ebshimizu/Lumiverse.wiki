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
This is a JSON file containing information about dumiverse and its dependencies. Run `npm build` in the directory containing package.json to install the npm dependencies that dumiverse requires.

## node_make.py
This is a python script that you can run to set up and build the module that will make native library calls to the Arnold renderer. To use it, execute the following command:
    
    python node_make.py -i <path_to_arnold_include_dir> -l <path_to_arnold_lib>

node_make.py will use the include path and library path you gave it to output a `binding.gyp` file that node uses to determine how to build the dumiverse module. If for some reason you intend to be calling `python node_make.py` more than once, you can set environment variables `ARNOLD_PATH_INCLUDE` and `ARNOLD_PATH_LIB` to avoid having to pass the same parameters every time you build the project.

*IMPORTANT NOTE:* As of 4/13/2016, this script does not work on windows. Apparently windows can't find the node-gyp executable if you execute `call(["node-gyp", "clean"])` in Python. In addition, for some reason Windows has trouble resolving some symbols in the linking phase when the module is being built. This server has only been tested in a Unix environment anyways, so you're probably safer just staying in Unix land for now. It would be very good to get this fixed for testing purposes though.

## binding_make.gyp
This is a skeleton file that is used by node_make.py to output a `binding.gyp` file. This file is the input / configuration file for node-gyp (the tool for building node modules), and the output binding.gyp file contains paths to the include dir and ai library file that you specified on the command line when calling `python node_make.py`. Hopefully you can completely ignore this file.

## Dumiverse.cpp, Dumiverse.h
These are the actual C++ files that contain the logic of our node module. Nothing more to say here, really.

## Dumiverse.i
This file is consumed by swig to create a file that is used by node-gyp when building our module. It basically outputs a C++ file with all of the necessary V8 logic to register our functions in the node module. Swig is called from node_make.py, and outputs a file called `Dumiverse_wrap.cxx` that is given as one of the source files in binding.gyp.

## dumiverse.js
Finally, this is the node web server code. It contains the code for listening to API endpoints, and making native calls to C++ libraries for rendering. Now that you're done building the dumiverse node module, you can start up the web server by executing the command:
    node dumiverse <port> <path to plugins dir>
where `port` is the port number that the server will listen on, and `path to plugins dir` is a string containing all of the paths that Arnold will search for when loading plugins for rendering. Here is an example call:
    node dumiverse.js 3000 "/usr3/dcv/MtoA/plug-ins;/usr3/dcv/MtoA/shaders;/home/dcv/Lumiverse/Lumiverse/source/LumiverseCore/lib/arnold/Driver"

# Using in Lumiverse