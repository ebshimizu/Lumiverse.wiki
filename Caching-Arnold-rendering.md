# Caching / Relighting

Lumiverse supports relighting for Arnold rendering. This means that if you have a static scene, you can update light nodes' RGB channels, change their intensity, and more without having to re-render the scene.

## Usage
To use it, all you need to do is include the following JSON entry in your rig's patch definition:

"cache_rendering":  true

At that point, Lumiverse should automatically switch to using relighting. Note that the first time you render a device will likely be pretty slow because Lumiverse has to create a basis image for each lighting device at the maximum image dimensions (1920 x 980) with a full light spectrum.

## Dependencies
- An Arnold SDK
- Lumiverse
- OpenEXR 2-2
- Ilmbase 2-2

NOTE: The only way that anyone can figure out how to build OpenEXR on windows is to disable shared libraries. Do that and it should work fine.

## Making the cache stale

For a given lighting device in Lumiverse, if you rotate the device, change its position, change its penumbra angle, or change its distance, it will cause the device's cached copy to be stale. Lumiverse should automatically re-render and refill the updated device in the cache next time you call render.

In addition, if you ever change the sampling rate it causes the entire cache to become stale. For this reason, it is recommended that you choose a high sample rate when you first fill the cache.

## Using with distributed renderer

To use caching with the distributed renderer, all you need to do is include JSON entries for both a distributed renderer and the cache JSON entry mentioned above, i.e.:
```
"distributed": {
    "host": "muir.graphics.cs.cmu.edu",
    "port": 4000
},
"cache_rendering":  true
```

## Color bug
There is a weird bug in the caching (or potentially somewhere else in Lumiverse) where we're not getting the correct value back from Arnold when we render. Here is a workflow to reproduce the issue:

1. Select a light node to render. Say it has RGB channels [.753, .351, 0].

2. Let m = [.753, .351, 0] be the RGB channel vector, X = [the image basis rendered when you tell Arnold the light at the node has the channels at m], let Y = [the image returned from Arnold when the light node is rendered with white light].

3. Currently, for some reason, X != m * Y. In other words, if we tell Arnold what the RGB channels are before an image is rendered, we're getting different results than if we render the scene with white light and then project the pixels onto the RGB channels afterwards.

4. After some discussion, it appears that this may be an issue with the buffer driver engine, as the pixel values returned by Arnold do not look correct compared to what we would expect.