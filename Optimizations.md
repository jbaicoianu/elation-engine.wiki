This page is intended to be a general running discussion of places with known hot-spots which could be optimized, as part of a deep dive into optimizing both memory usage, load times, and general runtime performance.

# Asset Loading
All asset loading is handled by Elation Engine's asset manager.  This system is responsible for fetching files from any number of storage backends (commonly HTTP, but also data URIs, File objects, or distributed filesystems like DAT and IPFS).  Assets are fetched asynchronously by the assetdownloader, then handed off to loaders by type (image, model, video, audio, etc).  Each one has their own performance characteristics which need to be considered separately.

## Models
Models are loaded using a pool of workers.  The number of workers is determined by looking at ```navigator.hardwareConcurrency``` which tells us the number of cores available to us.  We don't have any control over CPU affinity like we might in native environments, so we just create n-1 asset workers to leave one core available for the main thread,  and hope that the browser/OS handles scheduling intelligently.  

Inside the model loader worker script, we first determine whether the content is gzipped.  If it is, we inflate it and pass it on to the next step, otherwise the raw data is passed on to a function which determines the content type.  Based on this content type, we then pass it on to the model-specific loader - OBJ, glTF, FBX, DAE, etc.  Each of these loaders maps to the underlying THREE.Loader, so again, each of those implementations has its own performance characteristics and memory usage patterns - some are more optimized than others.

Once the loader has done its job, we usually end up with a THREE.Object3D containing the whole hierarchy of objects represented by the model we've just loaded.  We need to transfer this back to the main thread - here's one place where we get into trouble though.  The easiest way to get this whole hierarchy from our worker thread back to our main thread is by serializing it to JSON, but it turns out that's very inefficient.  

![Debugger showing memory and CPU usage of a 3d model loading in a worker](https://i.imgur.com/xHQDdUi.png)