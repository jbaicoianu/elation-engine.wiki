Status: proposal

A method is needed for defining groups of assets which are used by a scene.  This will simplify management and distribution of assets, and provide an easy way to import content from the web or from other marketplaces.  By tracking licenses associated with different Assets, we can automatically generate necessary attributions and licensing info for AssetPacks, allowing developers to easily pick AssetPacks which fit their application's licensing needs.

# Asset

An `Asset` defines a specific resource.  The following types of Assets should be supported:  

### AssetModel
 * src: URL to load model from
 * license: the licensing associated with this content
 * type: Collada, FBX, OBJ, JSON, STL, etc.

### AssetGeometry
 * src: URL to load geometry from
 * license: the licensing associated with this content

### AssetTexture
 * src: URL to load texture from
 * license: the licensing associated with this content

### AssetScript
 * src: URL to load script from
 * license: the licensing associated with this content

### AssetThing
 * src: URL to load thing definition from
 * license: the licensing associated with this content

### AssetShader
 * vertex: URL to load vertex shader from
 * fragment: URL to load fragment shader from
 * license: the licensing associated with this content

### AssetSound
 * src: URL to load sound from
 * loop
 * license: the licensing associated with this content

# AssetPack
A collection of any number of related `Asset` objects.  

 * src: URL to load AssetPack definition from